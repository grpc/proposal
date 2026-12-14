A93: xDS ExtProc Support
----
* Author(s): @markdroth
* Approver: @ejona86, @dfawley
* Implemented in: <language, ...>
* Last updated: 2026-10-05
* Discussion at: https://groups.google.com/g/grpc-io/c/AqqG4kkUc08

## Abstract

We will add support for the xDS ext_proc filter in gRPC, both on the
client and server sides.

## Background

The ext_proc filter provides support for making side-channel call-outs
to perform filtering/interception.

The ext_proc filter will use the existing infrastructure for xDS HTTP
filters, described in gRFC [A39].  We will support this filter on both
the gRPC client and server side.

Note that this filter will make use of the `allowed_grpc_services` map in
the bootstrap config and xDS header types described in [A102].  It will
also make use of the `trusted_xds_server` server feature introduced in
[A81].

### Related Proposals:
* [A39: xDS HTTP Filter Support][A39]
* [A81: xDS Authority Rewriting][A81]
* [A83: xDS GCP Authentication Filter][A83]
* [A102: xDS GrpcService Support][A102]
* [A106: xDS Unified Matcher and CEL Integration][A106] (pending)
* [A103: xDS Composite Filter][A103]
* [A79: Non-Per-Call Metrics Architecture][A79]
* [A66: OpenTelemetry Metrics][A66]
* [A110: Child Channel Options][A110]

[A39]: A39-xds-http-filters.md
[A81]: A81-xds-authority-rewriting.md
[A83]: A83-xds-gcp-authn-filter.md
[A102]: A102-xds-grpc-service.md
[A106]: https://github.com/grpc/proposal/pull/520
[A103]: A103-xds-composite-filter.md
[A79]: A79-non-per-call-metrics-architecture.md
[A66]: A66-otel-stats.md
[A110]: A110-child-channel-plugins.md

## Proposal

We will support the ext_proc filter in gRPC on both the client and
server side.

### Filter Behavior

For every event in the data plane RPC (client headers, client message,
client half-close, server headers, server message, and server trailers),
the filter can be configured to send the contents of that event to the
ext_proc server.  The responses from the ext_proc server will indicate
what modifications to make to the data plane RPC before allowing it to
proceed.  The specific behavior for each event is covered below.

For each data plane RPC, the first time the filter needs to send an event
to the ext_proc server, the filter will create a stream to the ext_proc
server.  That ext_proc stream will be associated with that data plane RPC,
and all communication with the ext_proc server for that specific data
plane RPC will be done on that ext_proc stream.  The filter will pass
the trace context from the data plane RPC to the ext_proc RPC, so that
the ext_proc RPC appears as a child span on the data plane RPC's trace.

#### ExtProc Side Channel

The ext_proc filter will create a gRPC channel to the ext_proc server.
It will use the mechanism described in [A102] to determine the server to
talk to and the channel credentials to use.

We do not want to recreate this channel on LDS or RDS updates, unless the
target URI or channel credentials change.  The ext_proc filter will use
the filter state retention mechanism described in [A83] to retain the
channel across updates.  Note that implementations may need additional
reference counting on the side channel to handle cases where an RPC is
already in flight when the LDS or RDS resource changes.

Implementations will use the mechanism described in [A110] to set
options for the side channel.

#### Events on the ext_proc Stream

On the ext_proc stream, the events sent and received must be in the same
order as on the data plane.  For client-to-server events, the order must
be headers, followed by zero or more messages, followed by a half-close.
For server-to-client events, the order must be headers, followed by zero
or more messages, followed by trailers (skipped for Trailers-Only, which
is represented on the ext_proc stream as headers with the EOS bit set).
It is fine to interleave client-to-server events with server-to-client
events, since the two directions are independent of each other.  It is
also fine for some of the events to be missing on the ext_proc stream;
for example, if the filter is not configured to send client headers but
is configured to send client messages, then it can start by sending a
client message.  But if two different events are sent on the stream,
they must be in the correct order relative to each other, both to and
from the ext_proc server.

When sending client headers, server headers, and server trailers events to
the ext_proc server, if not in [observability mode](#observability-mode),
the filter will hold on to the headers and wait for a response for that
event from the ext_proc server before allowing the event to proceed on
the data plane RPC.  The response from the ext_proc server will tell
the filter what modifications to make to the headers before allowing
them to proceed on the data plane RPC.

In contrast, when sending client or server messages to the ext_proc
server, if not in [observability mode](#observability-mode), the
filter will *not* hold on to the contents of those messages.  Instead,
the ext_proc server will be responsible for sending back the full set of
messages to be used on the data plane RPC.  That set of messages may have
absolutely no relationship to the messages originally sent to the ext_proc
server; the ext_proc server may decide to drop messages, modify messages,
pass messages back unmodified, or completely replace all of the messages
on the stream.  Note that the number of messages produced by the ext_proc
server may not match the number of messages originally sent to it.

A client half-close is represented to the ext_proc server as an
end-of-stream indicator on a header or message event, rather than being
a discrete event.

Events on the data plane RPC should be sent on the ext_proc stream as
they occur, even if the filter has not yet received a response from the
ext_proc server for a previous event.  For example, if the filter is
waiting for a response for client headers, if it sees a client message,
it can send the client message event on the ext_proc stream immediately
(assuming it is configured to send client messages).

When the data plane stream ends or is cancelled, the ext_proc
side-stream will be closed.  However, note that closing the side-stream
may be delayed in [observability mode](#observability-mode), as
described below.

#### Early Termination of the ext_proc Stream

The stream to the ext_proc server may be terminated at any time.

If the stream terminates with a non-OK status, then by default the
data plane RPC will be failed with INTERNAL status.  However, if the
`failure_mode_allow` config field is set to true and the filter is in
[observability mode](#observability-mode) or has not yet started sending
client or server messages to the ext_proc stream (which will be the case
if the body send mode is NONE), then the data plane RPC will instead be
allowed to continue, with no further action taken by the ext_proc filter.

If the stream terminates with OK status, that indicates to the filter that
it no longer needs to send any more events to the ext_proc server for
that data plane RPC; all remaining events may proceed on the data plane
RPC without any further action taken by the ext_proc filter.  However,
when not in [observability mode](#observability-mode), if the ext_proc
filter is configured to send request or response messages to the ext_proc
server, the ext_proc server must drain the stream of request or response
messages before terminating.  This is because the filter may have already
sent messages on the stream that the server has not yet seen, and if the
server never echoes them back, then the messages will simply be dropped
from the stream.  In order to avoid that, the following drain procedure
will be used for either the request or response directions, as per the
changes in https://github.com/envoyproxy/envoy/pull/45901:

1. The ext_proc server will send an ext_proc response with the
   `request_drain_requests` or `request_drain_responses` fields
   set to true.  The filter will react by sending a `request_body` or
   `response_body` message with the `drain_complete` field set to true
   on the ext_proc stream.  Note that at this point, the filter must stop
   reading messages from the data plane stream, so that flow control
   push-back occurs.
2. The ext_proc server will echo all messages received from the filter
   back to the filter without modification, until it sees the
   `drain_complete` message from the filter.  At that point, the
   ext_proc server will send a final body response with the
   `drain_complete` field set to true.
3. When the filter sees the `drain_complete` echoed back from the
   ext_proc server, it will resume reading messages from the data plane
   stream, and all such messages will proceed on the data plane stream
   without modification.

If the filter is not in observability mode, the ext_proc server has
not used the above procedure to drain the request or response messages,
and the ext_proc stream is terminated with an OK status, the filter will
treat it as if the ext_proc stream terminated with a non-OK status.

#### Payload Handling

The existing ext_proc protocol's handling of message payloads has a
significant impedance mismatch with gRPC.

The ext_proc protocol is designed for HTTP payloads, meaning that the
ext_proc client sends the raw contents of the HTTP/2 DATA frames to
the ext_proc server.  However, gRPC has its own framing of individual
messages inside of the HTTP/2 DATA frames.  An ext_proc server accessing
the payload for a gRPC stream is really going to be interested only in
the deframed gRPC messages, one at a time, not the raw DATA frames.

This means that any existing ext_proc server that wants to handle
gRPC traffic is going to have to handle deframing the gRPC messages from
the HTTP/2 DATA frames.  It will also need to handle buffering while
the payload is sent to it in chunks, because a single gRPC message could
be spread across multiple HTTP/2 DATA frames.  This is a fair amount of
work for the ext_proc server to do, so it seems better for the ext_proc
client to do the work of deframing the gRPC messages, and sending only
complete deframed messages to the ext_proc server, one at a time.

Furthermore, the ext_proc filter in gRPC will not actually have access
to the raw HTTP/2 DATA frames in the first place.  In our architecture,
the framing/deframing is handled in the transport layer, and filters
see only individual gRPC messages.  This means that an ext_proc filter
running on the gRPC client side will see the messages before they have
been framed to be sent by the transport, and an ext_proc filter running on
the gRPC server side will see the messages after they have been received
and deframed by the transport.

Therefore, we propose adding a new ext_proc `BodySendMode` called `GRPC`
(see https://github.com/envoyproxy/envoy/pull/38753).  This mode will
be similar to the existing `FULL_DUPLEX_STREAMED` mode, in which the
ext_proc client sends body chunks from the data plane stream to the
ext_proc server as it sees them, and the ext_proc server sends back body
chunks to be used on the data plane stream.  However, in the new `GRPC`
mode, the ext_proc client will handle the framing and deframing of gRPC
messages, so each body chunk sent to or from the ext_proc server will
be a complete, deframed gRPC message.

The new `GRPC` mode will be the only processing mode supported in gRPC.
It is desirable for Envoy to implement the same mode, so that users can
switch back and forth between proxy and proxyless data planes without
breaking their ext_proc servers.

Note that the new `GRPC` mode requires [flow control](#flow-control), as
described below.

gRPC implementations should structure their xDS HTTP filter APIs such that
the filter has access to the serialized bytes of each message rather than
the deserialized message, to avoid the overhead of repeated
serialization/deserialization on each message.  In other words, on the
client side, the filters should run after the message is serialized, and
on the server side, the filters should run before the message is
deserialized.

#### Interaction With Compression

There are a couple of unfortunate interactions between ext_proc and
compression.

In gRPC, the ext_proc filter will be above the compression code, which
means that messages sent to the ext_proc server will always be
uncompressed: for sent messages, compression will not happen until after
the ext_proc filter runs, and for received messages, decompression will
happen before the ext_proc filter runs.  However, in Envoy, the messages
may be either compressed or uncompressed, depending on whether the
sender compressed them before sending them to Envoy.  To expose this
difference to the ext_proc server, we have added a new field called
`grpc_message_compressed` in both the ext_proc request and response
message (see https://github.com/envoyproxy/envoy/pull/38753).  Envoy
will set this bit in the ext_proc request based on the corresponding
bit in the gRPC framing header, and it will propagate the bit from the
ext_proc response back to the gRPC framing header.  In gRPC, if an
ext_proc response sets this bit, the ext_proc filter will cancel the
ext_proc stream and treat it as if it failed with a non-OK status.

Note that there are security reasons why some messages should not be
compressed: it is insecure to compress sensitive payloads, as it provides
a side-channel to determine the unencrypted contents.  To address this,
gRPC's API allows applications to indicate that a given message should not
be compressed.  However, because the messages sent back by the ext_proc
server are not required to map one-to-one to the messages sent to the
ext_proc server, there is currently no way to preserve the bit set
by the application.  For now, the ext_proc filter will be required to
disable compression for messages received back from the ext_proc server.
If this becomes a problem in the future, we can consider adding yet
another knob to the ext_proc protocol to pass this bit from the data
plane to the ext_proc server and back.

#### Observability Mode

If the
[`observability_mode`](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L283)
config field is set to true, the contents of the data plane RPC events
are sent to the ext_proc server, but the ext_proc server is not expected
to make any modifications to the data plane RPC, so the data plane
RPC proceeds without waiting for a response from the ext_proc server.
Note that in this mode, all messages on the ext_proc stream will have the
[`observability_mode`](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L126)
field set.

In this mode, the filter will read messages from the ext_proc stream but
will immediately discard them without evaluating them.

In this mode, at the end of the data plane stream, the filter will wait
up to `deferred_close_timeout` for the ext_proc stream to close before
terminating it.  This gives a chance for the ext_proc server to finish
processing any in-flight events before the stream is cancelled.

#### Flow Control

Flow control must be handled properly in both normal mode and
[observability mode](#observability-mode).

In normal mode, flow control must be applied for each of the following
paths through the ext_proc code:

1. client messages from downstream to the ext_proc sidestream
2. client messages from the ext_proc sidestream to upstream
3. server messages from upstream to the ext_proc sidestream
4. server messages from the ext_proc sidestream to downstream

(Note that on the gRPC client side, "downstream" indicates the client
application and "upstream" indicates the transport, whereas on the
gRPC server side, "downstream" indicates the transport and "upstream"
indicates the server application.  The exact mechanisms for flow control
are different in the application APIs than in the transport, but in both
cases, there is some push-back signal to tell the sender to stop writing
when the receiver's buffer is full.)

Note that each of those paths is completely independent of any other and
therefore needs its own independent flow control push-back.  One challenge
here is that paths (2) and (4) are both pushing back to the same sender,
which is the ext_proc sidestream.  This imposes the possibility of a
deadlock.  For example, consider the following case:
- Downstream application needs to complete a bunch of writes before doing
  a read.
- Upstream application has done a whole bunch of writes, but since the
  downstream application hasn't yet done any reads, we need to apply
  push-back to the ext_proc stream.  But that would also apply push-back
  for the downstream-to-upstream messages.
- Because we have applied push-back to the downstream-to-upstream messages,
  the downstream application cannot finish its writes -- but because it is
  designed not to do any reads until it finishes its writes, it will never
  actually do any reads. Thus, it is deadlocked.

To avoid this kind of deadlock, we are introducing flow control in the
ext_proc protocol to allow pushing back on each path independently
in https://github.com/envoyproxy/envoy/pull/45509.  The mechanism is
modeled after [HTTP/2 flow
control](https://datatracker.ietf.org/doc/html/rfc9113#name-flow-control),
but we have taken some trade-offs to simplify implementations for
ext_proc servers in exchange for slightly less control over the exact
amount of bytes a sender may send.  The mechanism works as follows.

The sender for each of the four paths above will track the amount of
flow control window it has available.  Whenever it sends body data,
it must decrement its flow control window by the number of bytes that
it has sent.  When its flow control window is less than the amount of
body data it wishes to send, it may not send until it receives a window
update causing its flow control window to be large enough.

However, in GRPC body send mode, whenever the flow control window is
greater than zero, a sender may send a single message, even if the size of
that message exceeds the available flow control window.  At that point,
the flow control window will be negative and the sender must not send
the next message until it becomes positive.  This means that the
receiver can't completely cap the amount of bytes it will receive, but
it is necessary to deal with the fact that GRPC body send mode requires
sending complete messages at a time, rather than splitting them up into
DATA frames as HTTP/2 does, which would allow making incremental
progress.

Note that a `request_body` message containing no gRPC message but
setting the `end_of_stream` field to true (which would also set the
`end_of_stream_without_message` field to true) may be sent without any
available flow control window.  This is consistent with the fact that
the flow control window applies only to the message contents, which in
this case have zero length.

The initial window sizes for all four paths are set by the filter in
its initial message on the ext_proc sidestream.  Note that the initial
sizes for the to-sidestream windows are set by the sender, not the
receiver. This is because each sidestream may be routed to a different
ext_proc server instance, but there is no connection-level handshake to
set a default for that server instance, so the only alternative here would
be to have the ext_proc server instance set this on a per-stream basis,
which would require an additional round-trip and therefore hurt latency.
This unfortunately means that the ext_proc server instance has a bit less
control: as soon as it receives these initial values, it can immediately
send a window update that reduces the window, but it must be prepared
to handle any data that the sender has already sent.

As the receiver finishes processing data, it must send back a window
update telling the sender that it can send more data.  The window update
can be positive or negative.  The sender must immediately add this value
to its available flow control window for sending.  Note that the
available window is represented as a signed 64-bit integer;
implementations must cap at the limit of that type to avoid overflow.

The ext_proc filter will use this mechanism to handle push-back on each
path by not considering reads complete (and therefore releasing the flow
control back to the sender) until its corresponding write has passed flow
control at both the ext_proc and HTTP/2 layers.  For example, for path
(1) above, when reading client messages from downstream, the filter will
first wait until it has allocated enough ext_proc flow control (i.e.,
greater than zero) to send the message on the sidestream and then wait
for the write to the sidestream to clear flow control at the HTTP/2
layer for the sidestream, and only then will it release flow control
back to the downstream.

Filter implementations may determine the number of window bytes they
return as needed based on their own memory management requirements.
One simple implementation would be that as the filter processes each
message from the side-stream, it will send back a window update refilling
the number of bytes it just read.  However, implementations are also
free to determine window updates more dynamically based on memory usage;
for example, the C-core may use `ResourceQuota` to dynamically resize
flow control windows.  Note that care must be taken to avoid impacting
performance or causing deadlocks.  For example, to avoid chattiness
on the wire, it is undesirable to proactively send a window update if
the filter is not sending a message for some other reason; instead,
implementations should wait to send the window update until either the
next message is being sent or half of the flow control window is consumed,
whichever happens first.

In [observability mode](#observability-mode), flow control works a
little differently, because it does not read from the ext_proc
sidestream and therefore does not suffer from the deadlock problem
described above.  As a result, there is no need to support
ext_proc-level flow control in observability mode; we rely solely on the
normal HTTP/2-level flow control on the ext_proc sidestream.

However, there is a different wrinkle here.  For each of client messages
and server messages, there is a single stream being forwarded to two
different destinations instead of it being split into two separate
streams.  For example, for client messages on the gRPC client side,
instead of one stream from the application to the ext_proc server and
another stream from the ext_proc server to the data plane server, we
will have a single stream from the application that goes to both the
ext_proc server and the data plane server.

Specifically, on the gRPC client side, we have the following:

- client messages from the client application to both the ext_proc server
  and the data plane server
- server messages from the data plane server to both the ext_proc server
  and the client application

And on the gRPC server side, we have the following:

- client messages from the data plane client to both the ext_proc server
  and the server application
- server messages from the server application to both the ext_proc server
  and the data plane client

In any of those streams, if we are blocked sending a message to the
ext_proc server by flow control, then we need some push-back to the
originator of the stream, or else we would have to buffer messages to
be sent to the ext_proc server, which can cause OOMs.

For gRPC, we will address this problem by requiring the message to pass
flow control on both the data plane stream and the ext_proc stream before
we release flow control window back to the data plane stream.  Due to
differences in flow control semantics across languages, this will look a little
different in each one:

- In C-core, we will start the write on the ext_proc stream and the
  write on the data plane RPC in parallel, but we will not tell the
  sender that the write is complete until both writes have completed.
- In Java, the application has to explicitly check whether there is flow
  control push-back before doing a write.  For the purposes of that API,
  Java will not consider the flow control available until it passes flow
  control on both the ext_proc stream and on the data plane stream.
- In Go, a write is blocking and doesn't return until the write passes
  flow control.  So observability mode doesn't need to do anything
  special to handle flow control; it will simply not wait for the
  ext_proc response before sending the message on the data plane stream.

### Filter Configuration

The filter supports both a top-level configuration and an override
config.

#### Top-Level Configuration

We will support the following fields in the [`ExternalProcessor`
proto](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L101):
- [grpc_service](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L129):
  This field must be present.  It will be validated as described in [A102].
- [failure_mode_allow](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L177):
  By default, if the RPC to the ext_proc server fails with a non-OK
  status, the data plane RPC will be failed with status INTERNAL.  If
  this field is set to true, then the data plane RPC may instead be
  allowed to continue with no further action taken by the ext_proc filter.
  See [Early Termination of the ext_proc
  Stream](#early-termination-of-the-ext_proc-stream) for details.
- [processing_mode](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L181):
  Required.  Inside of it:
  - [request_header_mode](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/processing_mode.proto#L118),
    [response_header_mode](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/processing_mode.proto#L121),
    and
    [response_trailer_mode](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/processing_mode.proto#L133)
    will be supported as described in the proto file.
  - [request_body_mode](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/processing_mode.proto#L124)
    and
    [response_body_mode](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/processing_mode.proto#L127):
    The only modes we support here are
    [`NONE`](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/processing_mode.proto#L66)
    and `GRPC` (to be added).  Note that if response_body_mode is set to
    `GRPC`, then response_trailer_mode must be set to `SEND`.
  - We ignore the request_trailer_mode field, since gRPC never sends
    request trailers.
- [request_attributes](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L188)
  and
  [response_attributes](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L195):
  Attributes to be sent to ext_proc server along with client-to-server
  and server-to-client events, respectively.  Populated only on the
  first client-to-server and first server-to-client event, respectively.
  The set of supported attributes is the same as what we support for any
  CEL expression in xDS.  Any unsupported attribute name will be ignored.
  See [Attributes Sent to the
  ext_proc Server](#attributes-sent-to-the-ext_proc-server) below for details.
- [mutation_rules](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L225):
  Optional.  Validated as described in [A102].  See [Header
  Mutations](#header-mutations) for details.
- [forward_rules](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L237):
  Configures which headers from the data plane RPC will be included in
  the message to the ext_proc server.  In this message:
  - [allowed_headers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L386)
    and
    [disallowed_headers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L390):
    These fields behave as documented in the proto file.
- [disable_immediate_response](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L256):
  If true, then if the ext_proc server sends a message with the
  `immediate_response` field populated, the filter will act as if the
  ext_proc stream terminated with a non-OK status.
- [observability_mode](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L283):
  See [Observability Mode](#observability-mode) above.
- [deferred_close_timeout](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L305):
  In observability mode, the data plane stream may terminate before the
  ext_proc server has finished reading all data off of the ext_proc
  stream.  To avoid that, we delay closing the ext_proc stream from the
  client side for a short time after the data plane stream is destroyed.
  If unset, the delay is 5 seconds.  If present, the value must obey the
  restrictions specified in the [`google.protobuf.Duration`
  documentation](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#google.protobuf.Duration),
  and it must have a positive value.

The following fields will be ignored by gRPC:
- message_timeout and max_message_timeout: Message timeouts do not make
  sense in GRPC body send mode.
- http_service: It doesn't make sense for gRPC to support non-gRPC
  mechanisms for contacting the ext_proc server.
- stat_prefix: This does not apply to gRPC.
- filter_metadata, metadata_options, on_processing_response: gRPC does not
  currently support dynamic metadata.
- disable_clear_route_cache, route_cache_action: We don't currently support
  recomputing the route.  We could consider adding this in the future if we
  have a use-case for it.
- send_body_without_waiting_for_header_response: This is relevant only
  in `STREAMED` body send mode, which gRPC does not support.
- allow_mode_override and allowed_override_modes: The mode-override
  feature is complex to implement and does not seem very useful, so we
  are omitting it until and unless we encounter a use-case that needs it.

Any field not meeting the requirements above will cause the xDS resource
to be considered invalid and NACKed.

#### Override Configuration

We will support `typed_per_filter_config` config overrides for this
filter, as described in [A39].

The override config is represented as a
[`ExtProcPerRoute`](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L395)
proto.  Any field specified in this proto overrides the corresponding
field in the top-level config.  We will support the following fields in
this proto:
- [overrides](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L406):
  Optional.  Inside of it:
  - [processing_mode](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L414):
    Same as in top-level filter config.
  - [grpc_service](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L431):
    Same as in top-level filter config.
  - [request_attributes](https://github.com/envoyproxy/envoy/blob/72833beab4fdc87f7fc53ec31ab70fd734581720/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L442)
    and
    [response_attributes](https://github.com/envoyproxy/envoy/blob/72833beab4fdc87f7fc53ec31ab70fd734581720/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L447)
  - [failure_mode_allow](https://github.com/envoyproxy/envoy/blob/72833beab4fdc87f7fc53ec31ab70fd734581720/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L468C29-L468C47)
  - We will ignore the metadata_options field.
  - We will ignore the grpc_initial_metadata field.  Initial metadata
    can be set inside of the grpc_service field, so there's no need to
    support a separate way of setting it.

Any field not meeting the requirements above will cause the xDS resource
to be considered invalid and NACKed.

Note that we will not use the [`disabled`
field](https://github.com/envoyproxy/envoy/blob/72833beab4fdc87f7fc53ec31ab70fd734581720/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L420)
in the `ExtProcPerRoute` proto itself; instead, we will support disabling
via a more generic mechanism that can apply to any filter.  Specifically,
we will honor the `disabled` field in both the [`HttpFilter`
message](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/network/http_connection_manager/v3/http_connection_manager.proto#L1229)
in the HCM config and in the [`FilterConfig` wrapper
message](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/config/route/v3/route_components.proto#L2562)
that can be used in `typed_per_filter_config` fields.

Note that the most specific `typed_per_filter_config` will be used.  For
example, if there is an override config at the virtual host level that
disables the filter but then another config at the route level that does
not disable the filter, the filter will be enabled.

### Communication With the ext_proc Server

This section describes the protocol for communication with the ext_proc
server.

#### Messages Sent To the ext_proc Server

The [`ProcessingRequest`
message](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L62)
sent to the server will be populated as follows:
- [request_headers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L76)
  and
  [response_headers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L81).
  Populated when sending client headers or server headers, respectively.
  Inside of them:
  - [headers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L216):
    Contains the headers.
  - [end_of_stream](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L227):
    This will always be false for client headers.  For server headers,
    it will be true when the server sends a Trailers-Only response.
- [request_body](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L85)
  and
  [response_body](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L89).
  Populated when sending a client message or server message, respectively.
  Inside of them:
  - [body](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L235):
    Contains the serialized message.  Will be empty if the client sends
    a half-close when there is no message to send (i.e., if the client
    never sent any message on the stream, or if the half-close is sent
    after the filter has already sent the last message to the ext_proc
    server).
  - [end_of_stream](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L239):
    For client messages, may be true if the client sent a half-close at
    the same time as the last message.  For server messages, will always
    be false.
  - end_of_stream_without_message (new field being added in
    https://github.com/envoyproxy/envoy/pull/38753): Will be set to true
    if the client sends a half-close when there is no message to send
    (i.e., if the client never sent any message on the stream, or if
    the half-close is sent after the filter has already sent the last
    message to the ext_proc server).  This will never be true unless
    `end_of_stream` is true.
  - drain_complete (new field added in
    https://github.com/envoyproxy/envoy/pull/45901): Will be set to
    true when the ext_proc server requests a drain of either request or
    response messages.  See [Early Termination of the ext_proc
    Stream](#early-termination-of-the-ext_proc-stream) above.
  - grpc_message_compressed (new field being added in
    https://github.com/envoyproxy/envoy/pull/38753): Never set.
- [response_trailers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L103).
  Populated when sending server trailers.  Inside of it:
  - [trailers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L247):
    Contains the trailers.
- [attributes](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L113):
  See [Attributes Sent to the ext_proc
  Server](#attributes-sent-to-the-ext_proc-server) below.
- [observability_mode](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L126):
  Will be set to the value of the `observability_mode` config field.
- [protocol_config](https://github.com/envoyproxy/envoy/blob/564612e32eafc10a7a7fd490cdb5cc7149e5802b/api/envoy/service/ext_proc/v3/external_processor.proto#L153):
  Populated only on the first message that the filter sends on the
  ext_proc stream.  Inside of it:
  - [request_body_mode](https://github.com/envoyproxy/envoy/blob/564612e32eafc10a7a7fd490cdb5cc7149e5802b/api/envoy/service/ext_proc/v3/external_processor.proto#L67)
    and
    [response_body_mode](https://github.com/envoyproxy/envoy/blob/564612e32eafc10a7a7fd490cdb5cc7149e5802b/api/envoy/service/ext_proc/v3/external_processor.proto#L72):
    Populated from the filter config's processing mode.
  - The send_body_without_waiting_for_header_response field will never
    be set, since that applies only in STREAMED body send mode.
- `flow_control_init` (new field being added in
  https://github.com/envoyproxy/envoy/pull/45509): Will be populated on
  the first message sent on the ext_proc stream when not in
  observability mode.  All four initial window size fields must be set.
  A good default initial value is 65536, but implementations can raise
  or lower that based on their own memory management requirements.
- `client_window_update` (new field being added in
  https://github.com/envoyproxy/envoy/pull/45509): The filter will set
  this field to provide flow control window back to the ext_proc server,
  as described in [Flow Control](#flow-control) above.  The
  `window_increment_sidestream_to_upstream` field provides more window
  for client-to-server messages, whereas the
  `window_increment_sidestream_to_downstream` field provides more window
  for server-to-client messages.  Note that the `client_window_update`
  may be sent in a message by itself or along with another message that
  the filter was going to send anyway.
- Note: We will not populate request_trailers, because gRPC never sends
  request trailers.
- Note: We will not populate metadata_context, because gRPC does not
  support dynamic metadata.

#### Attributes Sent to the ext_proc Server

The
[`attributes`](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L113)
field in the ext_proc request will be populated based on the filter's
configuration.  The field will have only one entry, whose key will be
the fixed string `envoy.filters.http.ext_proc`, and the value will be a
`google.protobuf.Struct` message that contains a map from attribute name
to attribute value.

The list of attributes to include is specified by the
[`request_attributes`](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L188)
config field, for client-to-server events, or the
[`response_attributes`](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto#L195)
config field, for server-to-client events.

The set of supported attribute names is the same as what we support for
any CEL expression in xDS, as defined in [A106] and [A103].  However,
note that implementations do not necessarily need to implement this via
CEL; the only requirement is that each supported attribute is expanded
to the appropriate corresponding value.

For example, consider the case where the `request_attributes` config
field contains the attribute `request.path` and the filter is processing
an RPC to the method `Service.Method`.  When sending client headers,
client messages, or client half-close to the ext_proc server, the
`google.protobuf.Struct` message will contain an entry with key
`request.path` and value `/Service/Method`.

#### Messages Received From the ext_proc Server

We will handle the [`ProcessingResponse`](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L132)
as follows:
- [request_headers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L139)
  and
  [response_headers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L143).
  Sent in response to client headers and server headers, respectively.
  Inside of them:
  - [response](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L257).
    Inside of it:
    - [status](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L303):
      This must be `CONTINUE`.  gRPC will not support `CONTINUE_AND_REPLACE`,
      because those semantics don't work with gRPC; if that value is seen,
      the filter will cancel the ext_proc stream and treat it as if it
      failed with a non-OK status (see above for details).
    - [header_mutation](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L308):
      Header mutations.  See [Header Mutations](#header-mutations) below.
    - Note: We do not support body_mutation in response to headers.
      This field will be ignored in this context.
    - Note: We do not support trailers, since that works only with
      `CONTINUE_AND_REPLACE`.  This field will be ignored.
    - Note: We do not support clear_route_cache.
- [request_body](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L147)
  and
  [response_body](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L151):
  Sent in response to client messages and server messages, respectively.
  Inside of them:
  - [response](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L257).
    Inside of it:
    - [status](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L303):
      This must be `CONTINUE`.  gRPC will not support `CONTINUE_AND_REPLACE`,
      because those semantics don't work with gRPC; if that value is seen,
      the filter will cancel the ext_proc stream and treat it as if it
      failed with a non-OK status (see above for details).
    - [body_mutation](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L317):
      - [streamed_response](https://github.com/envoyproxy/envoy/blob/564612e32eafc10a7a7fd490cdb5cc7149e5802b/api/envoy/service/ext_proc/v3/external_processor.proto#L447):
        Replaces the original serialized message.  Within it:
        - [body](https://github.com/envoyproxy/envoy/blob/564612e32eafc10a7a7fd490cdb5cc7149e5802b/api/envoy/service/ext_proc/v3/external_processor.proto#L419):
          The serialized message body.
        - [end_of_stream](https://github.com/envoyproxy/envoy/blob/564612e32eafc10a7a7fd490cdb5cc7149e5802b/api/envoy/service/ext_proc/v3/external_processor.proto#L424C8-L424C21):
          If true, indicates that a half-close should be sent after the
          message.  Honored only on client-to-server messages.  If the
          server sets this but the client has not yet sent a half-close
          on the data plane RPC, then the ext_proc filter will need to
          read and discard subsequent messages that the client sends on
          the stream.  If this field is true in the response_body field,
          the filter will cancel the ext_proc stream and treat it as if
          it failed with a non-OK status (see above for details).
        - end_of_stream_without_message (new field being added in
          https://github.com/envoyproxy/envoy/pull/38753): Will be set to true
          to indicate a half-close with no message to send.  Ignored if
          end_of_stream is false.
        - drain_complete (new field added in
          https://github.com/envoyproxy/envoy/pull/45901): When true,
          indicates that the ext_proc server has finished flushing
          messages and the drain is complete.  See [Early Termination of the
          ext_proc Stream](#early-termination-of-the-ext_proc-stream) above.
        - grpc_message_compressed (new field being added in
          https://github.com/envoyproxy/envoy/pull/38753): If set to
          true, the filter will cancel the ext_proc stream and treat it
          as if it failed with a non-OK status (see above for details).
      - Note: We do not support body or clear_body.
    - Note: We do not support header_mutation in response to a body.
      This field will be ignored in this context.
    - Note: We do not support trailers, since that works only with
      `CONTINUE_AND_REPLACE`.  This field will be ignored.
    - Note: We do not support clear_route_cache.
- [response_trailers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L159):
  Sent in response to server trailers.  Inside of it:
  - [header_mutation](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L273):
    Header mutations.  See [Header Mutations](#header-mutations) below.
- [immediate_response](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L168):
  May be sent in response to any message from the data plane.  If sent
  in response to a server trailers event, sets the status and optionally
  headers to be included in the trailers.  If sent in response to any
  other event, then the behavior differs depending on whether the
  ext_proc filter is running on the gRPC client or the gRPC server.  On
  the gRPC client side, it will cause the data plane RPC to immediately
  fail with the specified status as if it were an out-of-band
  cancellation.  On the gRPC server side, it will cause the server to
  immediately send trailers with the specified status.  The filter may
  cancel the ext_proc stream after seeing this.  Inside this message:
  - [grpc_status](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L353):
    The status code to send on the data plane RPC.  If unset, we will
    use UNKNOWN.
  - [details](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L358):
    The status message to send on the data plane RPC.
  - [headers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L346):
    Headers to modify.  Use of these header modifications is best effort,
    depending on which event it was sent in response to and whether the
    filter is running in the gRPC client or server.  See [Header
    Mutations](#header-mutations) below for details.
  - We will ignore the status and body fields, since these don't apply
    to gRPC.
- request_drain_requests and request_drain_responses (new fields being
  added in https://github.com/envoyproxy/envoy/pull/45901): See [Early
  Termination of the ext_proc
  Stream](#early-termination-of-the-ext_proc-stream) above.
- `server_window_update` (new field being added in
  https://github.com/envoyproxy/envoy/pull/45509): Whenever the filter
  receives a message with this field set, it will increment its
  available flow control window for request messages by the amount in
  `window_increment_downstream_to_sidestream` and its available flow
  control window for response messages by the amount in
  `window_increment_upstream_to_sidestream`.  Note that the amount of
  available flow control window may go negative.
- We will ignore override_message_timeout, since GRPC body send mode
  does not support timeouts.
- We ignore the dynamic_metadata field, since it is not relevant to gRPC.
- We ignore the mode_override field, since we are not supporting this
  feature.

As mentioned above, note that the events sent back from the server must
be legal for the underlying data plane stream.  In the client-to-server
direction, headers must come before body, and nothing must come after
end-of-stream.  In the server-to-client direction, headers must come
before body, trailers must come after body, and nothing must come after
end-of-stream.  So, for example, if the client sends a client headers event
and a client message event and the ext_proc server responds to the client
message event first, that is considered a protocol error.  The filter
will treat that as if the ext_proc stream failed with a non-OK status.

It is also a protocol error if the ext_proc server sends an event that
the filter is not configured to send.  For example, if the filter is
configured to not send client headers, then it will be considered a
protocol error if the ext_proc server sends a response for client
headers.

Note that if the filter is configured to send client or server messages,
it is valid for the ext_proc server to send client or server messages
before the filter has sent any such messages to the ext_proc server.
This would happen in a case where the ext_proc server wishes to insert
messages at the start of the stream.

#### Header Mutations

The ext_proc filter will leverage the same header mutation types as
defined in [A102].

When responding to a client headers, server headers, or server trailers
event, the ext_proc server can return a
[`HeaderMutation`](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L369)
message that says how to mutate the headers.  That message will be
handled as follows:
- [set_headers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L375):
  Headers to add or modify.  This is a repeated
  `envoy.config.core.v3.HeaderValueOption` message, which will be handled
  as described in [A102].
- [remove_headers](https://github.com/envoyproxy/envoy/blob/cdd19052348f7f6d85910605d957ba4fe0538aec/api/envoy/service/ext_proc/v3/external_processor.proto#L379):
  Headers to remove.  Each entry must be a valid gRPC header name.

If any of the above fields fails validation, the ext_proc filter will
treat the ext_proc stream as having failed.  The data plane RPC will
then be handled based on the value of the `failure_mode_allow` config
field.  See [Early Termination of the ext_proc
Stream](#early-termination-of-the-ext_proc-stream) for details.

All mutations (additions, modifications, and removals) are subject to the
rules in the `mutation_rules` field in the filter config.  This field is
an `envoy.config.common.mutation_rules.v3.HeaderMutationRules` message,
which will be handled as described in [A102].

### Metrics

The ext_proc filter will export metrics using the non-per-call metrics
architecture defined in [A79].  There will be a separate set of metrics
on client side and server side, because (a) there are additional labels
that are relevant on the client but not on the server, and (b) it may be
useful to differentiate between ext_proc behavior on the client vs. the
server.

All metrics added in this proposal will start as experimental and
therefore off by default.  The long term goal will be to
de-experimentalize them and have them be on by default, but the exact
criteria for that change are TBD.

#### Client-Side Metrics

The client-side metrics will have the following labels:

| Name        | Disposition | Description |
| ----------- | ----------- | ----------- |
| grpc.target | required | The target of the gRPC channel in which ext_proc is used, as defined in [A66]. |

The following client-side metrics will be exported:

| Name          | Type  | Unit  | Labels  | Description |
| ------------- | ----- | ----- | ------- | ----------- |
| grpc.client_ext_proc.client_headers_duration | Histogram | s | grpc.target | Time between when the ext_proc filter sees the client's headers and when it allows those headers to continue on to the next filter. |
| grpc.client_ext_proc.client_half_close_duration | Histogram | s | grpc.target | Time between when the ext_proc filter sees the client's half-close and when it allows that half-close to continue on to the next filter. |
| grpc.client_ext_proc.server_headers_duration | Histogram | s | grpc.target | Time between when the ext_proc filter sees the server's headers and when it allows those headers to continue on to the next filter. |
| grpc.client_ext_proc.server_trailers_duration | Histogram | s | grpc.target | Time between when the ext_proc filter sees the server's trailers and when it allows those trailers to continue on to the next filter. |

#### Server-Side Metrics

The following server-side metrics will be exported:

| Name          | Type  | Unit  | Labels  | Description |
| ------------- | ----- | ----- | ------- | ----------- |
| grpc.server_ext_proc.client_headers_duration | Histogram | s | | Time between when the ext_proc filter sees the client's headers and when it allows those headers to continue on to the next filter. |
| grpc.server_ext_proc.client_half_close_duration | Histogram | s | | Time between when the ext_proc filter sees the client's half-close and when it allows that half-close to continue on to the next filter. |
| grpc.server_ext_proc.server_headers_duration | Histogram | s | | Time between when the ext_proc filter sees the server's headers and when it allows those headers to continue on to the next filter. |
| grpc.server_ext_proc.server_trailers_duration | Histogram | s | | Time between when the ext_proc filter sees the server's trailers and when it allows those trailers to continue on to the next filter. |

### Temporary environment variable protection

Because implementations are likely to add support for ext_proc on the
client and server sides at different times, we will have a separate
environment variable guarding the functionality on each side.

Support for the ext_proc filter will be guarded
by the `GRPC_EXPERIMENTAL_XDS_EXT_PROC_ON_CLIENT` and
`GRPC_EXPERIMENTAL_XDS_EXT_PROC_ON_SERVER` environment variables on the
client and server sides respectively.  These guards will be removed once
the feature passes interop tests.

## Rationale

For payload handling, we could have considered having the gRPC ext_proc
filter artificially add the 5-byte gRPC frame header to each message
that we send to the ext_proc server.  However, this seems like a
sub-optimal approach, for the following reasons:
- It would still not work for streaming cases, where the ext_proc server
  needs to be able to modify individual messages as they are sent,
  rather than only modifying the entire stream as a single payload.
- It would waste bandwidth sending data that really isn't useful.
- It would not avoid the need for the ext_proc server to handle the
  gRPC framing.
- It would further spread use of the gRPC framing to ext_proc servers,
  which will make it awkward for gRPC to support other transports with
  different framing in the future.
- It would fail to represent the actual data as sent on the wire when
  compression is used, because the "is_compressed" byte wouldn't be set
  correctly, and the bytes themselves will not actually be compressed.
  (See [Interaction With Compression](#interaction-with-compression)
  above for details.)

We considered supporting non-streaming body send modes, but that would
have significantly increased latency for streaming RPCs, because we would
have needed to wait a full RTT with the ext_proc server between each
message on the stream.  We also considered a more pipelined approach
where the data plane would have queued the messages and the ext_proc
server would have been required to send back a response for each message
indicating an optional replacement, but that approach would have
not allowed the ext_proc server to modify the number of messages on
the stream.

## Implementation

Will be implemented in C-core, Java, Go, and Node.
