AXXX: xDS Server-Side OpenTelemetry Access Logging
----
* Author(s): bpawan
* Approver: <TBD>
* Implemented in: <language, ...>
* Last updated: 2026-12-12
* Discussion at: <TBD>

## Abstract

This gRPC Request for Comments (gRFC) adds support for the xDS `HttpConnectionManager.access_log` field with `OpenTelemetryAccessLogConfig` on xDS-enabled gRPC servers. For each server Remote Procedure Call (RPC) and active access logger, gRPC emits one OpenTelemetry Protocol (OTLP) `LogRecord` to a control-plane-configured collector.

## Background

In proxyless service mesh deployments, an xDS control plane configures gRPC servers directly using Listener Discovery Service (LDS) `Listener` resources and their embedded HTTP Connection Manager (HCM) network filter configurations (see [A36]). Per-RPC access logging can be used for auditing, traffic accounting, and operational debugging. Today, gRPC xDS servers ignore `HttpConnectionManager.access_log`.

Without native xDS access logging in gRPC, every application team must maintain custom server interceptors, which prevents dynamic control-plane enablement and allows inconsistent or bypassed logging.

The xDS API defines a standard extension for structured access logging over OTLP:

* `envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager.access_log` holds a list of `envoy.config.accesslog.v3.AccessLog` entries.
* Each `AccessLog` entry configures an access logger extension via `typed_config`. For OTLP access logs, `typed_config` wraps `envoy.extensions.access_loggers.open_telemetry.v3.OpenTelemetryAccessLogConfig`.
* Each log record's `body` and `attributes` use xDS substitution formatters (such as `%REQ(user-agent)%`, `%GRPC_STATUS%`, and `%DURATION%`) to project per-RPC request, response, trailer, connection, and timing fields into OTLP `AnyValue` entries.
* Log records are batched and exported off the RPC hot path via unary gRPC calls to `/opentelemetry.proto.collector.logs.v1.LogsService/Export`.

Separately, gRPC supports application-configured OpenTelemetry (OTel) metrics plugins (see [A66]), xDS HTTP filters (see [A39]), and xDS side-channel services via `GrpcService` (see [A102]) for filters such as `ext_authz` (see [A92]). Because xDS access logging is pushed dynamically by the control plane without application configuration and must reflect request header mutations applied by xDS HTTP filters, access logging runs inside the gRPC xDS server data plane independently of any application-configured OTel metrics plugin.

### Goals

* Support `HttpConnectionManager.access_log` with `OpenTelemetryAccessLogConfig` on xDS-enabled gRPC servers.
* Allow an xDS control plane to enable, update, and disable server-side OTLP access logging without application code or application-level configuration changes (gated during initial rollout by a temporary experimental environment variable).
* Emit one OTLP `LogRecord` per server RPC per active access logger, capturing request headers after xDS HTTP filter mutations (such as `ext_authz`) as well as RPCs rejected by xDS routing, xDS HTTP filters, or unimplemented method handlers.
* Delegate collector target resolution, credentials, deadlines, and initial metadata to `GrpcService` (see [A102]).
* Support a portable core subset of xDS substitution formatters while accepting unknown or deferred formatters gracefully (`"-"`) for forward compatibility.

### Non-Goals

* **Client-side access logging**: Client-side xDS `ApiListener` resources ignore `HttpConnectionManager.access_log`.
* **Non-OTel access logger extensions and OTLP/HTTP**: Access logger types other than `OpenTelemetryAccessLogConfig` (such as `FileAccessLog` or `HttpGrpcAccessLog`), `TypedStruct`-wrapped loggers, and the `http_service` OTLP/HTTP transport (when configured alone) are not supported and are ignored.
* **Deprecated `common_config` and `AccessLog.filter`**: Deprecated `OpenTelemetryAccessLogConfig.common_config` is not supported and is ignored (when configured alone). `AccessLog.filter` is not supported in this proposal and is ignored (all RPCs are logged).
* **Trace context correlation**: `%TRACE_ID%`, `%SPAN_ID%`, and the `trace_id`, `span_id`, and `flags` fields on OTLP `LogRecord` are out of scope in this proposal and remain unset. Servers can log incoming trace headers directly via `%REQ(traceparent)%`.
* **Advanced formatter extensions and proxy-only fields**: Custom `formatters` extensions, `resource_detectors`, `filter_state_objects_to_log`, `custom_tags`, local-timezone/emit-time formatters, Classless Inter-Domain Routing (CIDR) masking, `%HOSTNAME%`, `%UNIQUE_ID%`, upstream/proxy-only operators, HTTP/3 operators, Common Expression Language (CEL) operators, and Transport Layer Security (TLS) peer certificate detail operators are out of scope.
* **Exporter telemetry metrics**: Formal OTel metrics for access-log export counts or drop counts are out of scope.

### Related Proposals:

* [A36: xDS-Enabled Servers][A36]
* [A39: xDS HTTP Filter Support][A39]
* [A41: xDS RBAC Support][A41]
* [A66: OpenTelemetry Metrics][A66]
* [A92: xDS ExtAuthz Support][A92] (Work in Progress)
* [A102: xDS GrpcService Support and Header Representations][A102]
* [A103: xDS Composite Filter][A103]

[A36]: A36-xds-for-servers.md
[A39]: A39-xds-http-filters.md
[A41]: A41-xds-rbac.md
[A66]: A66-otel-stats.md
[A92]: https://github.com/grpc/proposal/pull/481
[A102]: A102-xds-grpc-service.md
[A103]: A103-xds-composite-filter.md

## Proposal

### Architecture Overview

An xDS-enabled gRPC server validates and compiles `HttpConnectionManager.access_log` for each `FilterChain` in an LDS `Listener` resource. Each active `OpenTelemetryAccessLogConfig` compiles into an immutable formatter plan paired with a ref-counted OTel Logs Software Development Kit (SDK) `LoggerProvider` sink (`BatchLogRecordProcessor` + custom `GrpcService` `LogRecordExporter`) backed by a shared `GrpcService` side channel (see [A102]).

On every server RPC, an internal per-RPC call tracer (`AccessLogCallTracer`) observes RPC lifecycle events synchronously on the RPC thread with zero blocking I/O. When the RPC finishes (normally or via early rejection), the tracer evaluates compiled templates and enqueues one OTLP `LogRecord` per active logger into the OTel Logs SDK for asynchronous batched export on a background worker.

```text
  xDS Control Plane
         |  LDS (FilterChain -> HttpConnectionManager.access_log)
         v
  [LDS Validation & Compilation] -> Compiled Templates + Ref-Counted LoggerProvider Sink

  ======================== RPC HOT PATH (SYNC / NON-BLOCKING) ===========================

  Client
    |
    v
  [Transport: stream start] ----(start, peer/TLS, ------> +-----------------------------+
    |                            fallback req hdrs)       |    AccessLogCallTracer      |
    v                                                     | (sync; zero blocking I/O)   |
  [Method Dispatch & xDS Route Matching]                  |                             |
    | --(UNIMPLEMENTED / route UNAVAILABLE)-------------> | - Records start, peer/TLS,  |
    v                                                     |   post-filter req hdrs,     |
  [xDS HTTP Filters]                                      |   bytes, resp hdrs,         |
    | --(mid-chain filter denial + latest req hdrs)-----> |   trailers, status          |
    | --(post-filter req hdrs snapshot)-----------------> |                             |
    v                                                     | - On ANY call end, formats  |
  [Application Interceptors & Handler]                    |   & enqueues 1 LogRecord    |
    |                                                     |   per active logger         |
    v                                                     |                             |
  [Transport: resp hdrs, msgs, trailers, end]             |                             |
    | --(msgs, resp hdrs, trailers, status)-------------> +--------------+--------------+
                                                                         |
                                                                         | (non-blocking enqueue)
  ========================= BACKGROUND WORKER (OFF HOT PATH) ============|===============
                                                                         v
                                                          [OTel Logs SDK BatchLogRecordProcessor]
                                                                         | (async batch/flush)
                                                                         v
                                                          [Custom GrpcService LogRecordExporter]
                                                                         | unary LogsService/Export
                                                                         v (shared GrpcService side channel)
                                                                   OTLP Collector
```

### xDS Resource Validation

#### Listener Scope

* **Server Listeners**: When `GRPC_EXPERIMENTAL_XDS_OTEL_ACCESS_LOG` is enabled (see [Temporary environment variable protection](#temporary-environment-variable-protection)), gRPC MUST validate `HttpConnectionManager.access_log` on every `FilterChain` (and `default_filter_chain`, if present) inside an xDS server `Listener` resource (see [A36]). An empty `access_log` list (or a list where all entries are ignored) is valid and disables access logging for that `FilterChain`. Validation failures MUST cause a Negative Acknowledgment (NACK) of the `Listener` resource.
* **Sibling HCM access-log fields**: `access_log_flush_interval`, `flush_access_log_on_new_request`, and `access_log_options` MUST be ignored (these deprecated or HCM-level options control multi-record periodic, request-start, or tunnel-establishment logging, whereas this proposal emits one record per RPC at call end).
* **Client `ApiListener`**: Client-side `ApiListener` resources MUST ignore `HttpConnectionManager.access_log` without validating or NACKing its contents.

#### `envoy.config.accesslog.v3.AccessLog`

Each element of `HttpConnectionManager.access_log` is an `envoy.config.accesslog.v3.AccessLog` message validated as follows:

| Field | Handling | Validation Rules |
| :--- | :--- | :--- |
| `name` | Optional (diagnostic only) | MAY be empty or an arbitrary string and need not be unique across `access_log` entries; used only in diagnostic warning logs. |
| `filter` | Ignored | Currently unsupported and MUST be ignored; all RPCs are logged. If the entry's `typed_config` is an active `OpenTelemetryAccessLogConfig` and `filter` is set, implementations SHOULD emit a config-time warning once per `Listener` update. |
| `typed_config` | Supported | Implementations MUST match `Any.type_url` using standard xDS `Any` type-name resolution ([A39]) for `type.googleapis.com/envoy.extensions.access_loggers.open_telemetry.v3.OpenTelemetryAccessLogConfig`. If the enclosing `config_type` `oneof` is unset, `Any.type_url` is empty (`""`), or `typed_config` contains any other protobuf type (including any `xds.type.v3.TypedStruct` or `udpa.type.v1.TypedStruct`), implementations MUST ignore this `AccessLog` entry and SHOULD emit a config-time warning once per `Listener` update. If `typed_config` matches `OpenTelemetryAccessLogConfig` and fails protobuf deserialization, it MUST cause the `Listener` resource to be NACKed. |

#### `envoy.extensions.access_loggers.open_telemetry.v3.OpenTelemetryAccessLogConfig`

First, validate the mutually exclusive transport fields (`grpc_service`, `http_service`, `common_config`) in order. Any present `common_config` message (even an empty `common_config: {}`) counts as set for this 3-way check, matching the mutual-exclusion contract in `logs_service.proto`:

1. If **more than one** of `{grpc_service, http_service, common_config}` is set: MUST cause the `Listener` resource to be NACKed.
2. If **none** of `{grpc_service, http_service, common_config}` is set: MUST cause the `Listener` resource to be NACKed.
3. If **only `http_service`** or **only `common_config`** is set: implementations MUST ignore this `AccessLog` entry and skip validating all remaining fields on this entry; they SHOULD emit a config-time warning once per `Listener` update.
4. If **only `grpc_service`** is set: validate `grpc_service` and all remaining fields per the table below:

| Field | Handling | Validation Rules |
| :--- | :--- | :--- |
| `grpc_service` | Supported | MUST be validated per xDS GrpcService Support ([A102]) (in particular: `google_grpc` MUST be set and `envoy_grpc` MUST cause the `Listener` resource to be NACKed; enforce `trusted_xds_server` in the bootstrap config or bootstrap `allowed_grpc_services`; validate `target_uri` and `timeout`, where any set `timeout` MUST be a valid positive `google.protobuf.Duration`). When the xDS server does not have `trusted_xds_server` in the bootstrap config, `GrpcService` credentials and `initial_metadata` MUST be ignored without validation (so invalid untrusted `initial_metadata` does not NACK in one language and ACK in another). |
| `log_name` | Supported | Optional string. Populates the built-in `log_name` resource attribute when non-empty and `disable_builtin_labels` is `false`. |
| `disable_builtin_labels` | Supported | Optional boolean (default `false`). When `true`, suppresses built-in resource attributes. |
| `resource_attributes` | Supported | Optional `opentelemetry.proto.common.v1.KeyValueList`. Static values (NOT evaluated as substitution formatters). Validated per [`AnyValue` Validation](#anyvalue-validation). |
| `body` | Supported | Optional `opentelemetry.proto.common.v1.AnyValue`. Validated per [`AnyValue` Validation](#anyvalue-validation) with substitution formatting enabled on `string_value`. Unset or `VALUE_NOT_SET` leaves `LogRecord.body` unset. |
| `attributes` | Supported | Optional `opentelemetry.proto.common.v1.KeyValueList`. Validated per [`AnyValue` Validation](#anyvalue-validation) with substitution formatting enabled on `string_value`. Leaving both `body` unset and `attributes` empty is valid (emits a timestamp-only `LogRecord`). |
| `buffer_flush_interval` | Supported | Optional `google.protobuf.Duration`. Default: `1s`. If set, MUST be a valid protobuf `Duration` strictly greater than `0`; otherwise MUST cause the `Listener` resource to be NACKed. |
| `buffer_size_bytes` | Supported | Optional `google.protobuf.UInt32Value`. Default: `16384` bytes (16 KiB). `0` triggers immediate async export (`max_export_batch_size = 1`). |
| `stat_prefix`, `formatters`, `resource_detectors`, `filter_state_objects_to_log`, `custom_tags` | Ignored | Unsupported optional fields; MUST be ignored silently and not validated (matching xDS GrpcService Support ([A102])). |

#### `AnyValue` Validation

For `OpenTelemetryAccessLogConfig.resource_attributes`, `body`, and `attributes`:

* **`string_value`**: In `body` and `attributes`, parsed as a substitution formatter template at LDS validation time (an empty string `""` is valid and produces `""`). In `resource_attributes`, stored verbatim without template parsing.
* **Recursive nesting depth (`kvlist_value` and `array_value`)**: Define `validateAnyValue(any_value, depth)` starting at `depth = 0` for `body` and each top-level `KeyValue.value` in `resource_attributes` and `attributes`. For each child `AnyValue` inside `array_value.values` or `kvlist_value.values`, recurse with `depth + 1`. Any `AnyValue` encountered at `depth > 8` MUST cause the `Listener` resource to be NACKed, matching xDS Composite Filter ([A103]). For example, a scalar or an empty container (`array_value{}` or `kvlist_value{}`) at `depth == 8` is valid, while any child `AnyValue` at `depth == 9` MUST NACK.
* **Empty attribute keys**: An empty `KeyValue.key` (`""`) in `attributes`, `resource_attributes`, or any nested `kvlist_value` MUST cause the `Listener` resource to be NACKed.
* **Validate before deduplication**: Implementations MUST validate **all** `KeyValue` entries in `resource_attributes`, `attributes`, and nested `kvlist_value` maps (including earlier entries shadowed by later duplicate keys) before applying compile-time last-value-wins deduplication.
* **Static scalars (`int_value`, `bool_value`, `double_value`, `bytes_value`)**: Accepted and emitted verbatim without substitution formatting.
* **Unset `KeyValue.value` or unset `value` oneof (`VALUE_NOT_SET`)**: On top-level `body`, leaves `LogRecord.body` unset. Inside `attributes`, `resource_attributes`, `kvlist_value`, or `array_value`, accepted and emitted as an empty `AnyValue{}`.
* **Unknown `AnyValue` oneof variants**: Any unknown or unsupported `AnyValue` oneof variant (for example, OTLP v1.10+ string-table fields) MUST be ignored and treated as `VALUE_NOT_SET` above.

### Substitution Formatter Specification

#### Template Grammar and Forward Compatibility

Each `string_value` template in `body` or `attributes` is a sequence of literal text and `%`-delimited substitution tokens:

```text
template      := ( literal | "%%" | command_token )*
literal       := [^%]+
command_token := "%" COMMAND_NAME [ "(" ARGS ")" ] [ ":" MAX_LEN ] "%"
COMMAND_NAME  := [A-Z0-9_]+
ARGS          := ( [^()] | "(" ARGS ")" )*
MAX_LEN       := [1-9][0-9]*
```

Parsing and validation rules:

1. **Escaped percent (`%%`)**: Evaluates to a literal `"%"`.
2. **Malformed template syntax (NACK)**: An unclosed `%`, an empty `COMMAND_NAME` (such as `%()%` or `%:5%`), invalid `COMMAND_NAME` characters, unbalanced/unclosed parentheses in `ARGS`, stray text between `)` and `:` or `%`, or a `MAX_LEN` that does not match `[1-9][0-9]*` (for example, leading zero `:05`, explicit sign `:+5`, `:0`, `:-5`, `:abc`, `:`) or exceeds `2147483647` MUST cause the `Listener` resource to be NACKed.
3. **Supported command argument validation (NACK)**: If `COMMAND_NAME` is in the [Supported Formatters](#supported-formatters) table below, its `ARGS` MUST be validated per the table. Empty parentheses `()` on any supported command MUST cause the `Listener` resource to be NACKed. Whitespace inside `ARGS` is significant and MUST NOT be trimmed (for example, `%REQ( foo )%` and `%GRPC_STATUS( NUMBER )%` MUST NACK, whereas spaces inside `%START_TIME(FMT)%` are emitted verbatim as literal characters).
4. **Universal `:MAX_LEN` truncation**: Optional `:MAX_LEN` is accepted on **all** commands (supported and unknown) and truncates the command's formatted output to at most `MAX_LEN` Unicode code points (never splitting a multi-byte UTF-8 sequence). Invalid UTF-8 replacement with `U+FFFD` (Rule 6) MUST occur before counting code points for `:MAX_LEN`.
5. **Unknown or deferred commands (Accept -> `"-"`)**: If `COMMAND_NAME` is syntactically valid per the grammar above—including balanced `ARGS` that may be empty (`%UNKNOWN()%`) or may contain `%` or `%%`—and is not in the [Supported Formatters](#supported-formatters) table, gRPC MUST accept the configuration and compile that token as the constant string `"-"`. Parsers MUST scan balanced parentheses in `ARGS` iteratively (using a depth counter rather than unbounded recursion) to prevent stack overflow on malicious inputs.
6. **Missing runtime values and output type**: When a supported command has no value for an RPC, it evaluates to `"-"`. Evaluated template results are always emitted as valid UTF-8 OTLP `string_value` (never coerced to integer or boolean); any invalid UTF-8 bytes from transport strings MUST be replaced with `U+FFFD`.

#### Supported Formatters

gRPC servers MUST support the following 16 core formatter entries (20 command names including aliases). All commands accept optional `:MAX_LEN` truncation per Rule 4 above.

| Command | Arguments | Output Description |
| :--- | :--- | :--- |
| `%START_TIME[(FMT)]%` | Optional portable Coordinated Universal Time (UTC) time format `FMT` | RPC start time in UTC (same clamped start timestamp as `LogRecord.time_unix_nano`). Default format: `%Y-%m-%dT%H:%M:%E3SZ`. |
| `%DURATION%` | None (NACK if given) | Total RPC duration in whole milliseconds (`max(0, floor(duration_ms))` via monotonic clock; `0` if `< 1ms`). |
| `%BYTES_RECEIVED%` | None (NACK if given) | Total compressed request message payload bytes received on the stream (`0` if none; matches OpenTelemetry Metrics ([A66])). |
| `%BYTES_SENT%` | None (NACK if given) | Total compressed response message payload bytes sent on the stream (`0` if none; matches OpenTelemetry Metrics ([A66])). |
| `%REQUEST_HEADER(X[?Y])%` / `%REQ(X[?Y])%` | Required header `X`, optional fallback `?Y` | Request header value after xDS HTTP filters (and before application handlers). |
| `%RESPONSE_HEADER(X[?Y])%` / `%RESP(X[?Y])%` | Required header `X`, optional fallback `?Y` | Response initial metadata value sent by the server. |
| `%RESPONSE_TRAILER(X[?Y])%` / `%TRAILER(X[?Y])%` | Required header `X`, optional fallback `?Y` | Response trailing metadata value sent by the server. |
| `%PATH%` | None (NACK if given) | Request `:path` after xDS HTTP filters (for example, `/pkg.Service/Method`). |
| `%REQUESTED_SERVER_NAME[(X[:Y])]%` | Optional `X` (`SNI_ONLY` default, `SNI_FIRST`, `HOST_FIRST`) and `:Y` (`ORIG_OR_HOST` default, `HOST`, `ORIG`). Invalid `X`, invalid `Y`, or dangling `:` (such as `:HOST` or `SNI_ONLY:`) MUST NACK. | TLS Server Name Indication (SNI) and/or `:authority` header per `(X:Y)`. |
| `%GRPC_STATUS[(X)]%` | Optional `X` (`CAMEL_STRING` default, `SNAKE_STRING`, `NUMBER`). Invalid `X` MUST NACK. | Final gRPC status code formatted per [Canonical gRPC Status Table](#canonical-grpc-status-table). |
| `%GRPC_STATUS_NUMBER%` | None (NACK if given) | Final gRPC status code as a base-10 integer string (equivalent to `%GRPC_STATUS(NUMBER)%`). |
| `%PROTOCOL%` | None (NACK if given) | Emits `"HTTP/2"` for HTTP/2 gRPC transports (or `"-"` if unavailable). |
| `%RESPONSE_CODE%` | None (NACK if given) | `"200"` if the server initiated response headers or Trailers-Only headers (a single HTTP/2 `HEADERS` frame with `END_STREAM` carrying trailers) on the stream, or `"0"` otherwise. |
| `%DOWNSTREAM_REMOTE_ADDRESS%` | None (NACK if given) | Client peer address with port: IPv4 (including IPv4-mapped IPv6 unmapped to IPv4, e.g., `10.1.2.3:51234`), IPv6 in canonical RFC 5952 compressed form in brackets with `%zone` stripped (`[2001:db8:1::5]:51234`), or raw Unix Domain Socket (UDS) path without `unix:` prefix (`"-"` if unnamed). |
| `%DOWNSTREAM_REMOTE_ADDRESS_WITHOUT_PORT%` | None (NACK if given) | Client peer address without port: IPv4 (including IPv4-mapped IPv6 unmapped to IPv4), IPv6 in canonical RFC 5952 compressed form without brackets and with `%zone` stripped, or raw UDS path without `unix:` prefix (`"-"` if unnamed). |
| `%DOWNSTREAM_REMOTE_PORT%` / `%DOWNSTREAM_DIRECT_REMOTE_PORT%` | None (NACK if given) | Client peer port as base-10 integer (`"-"` for non-IP transports such as UDS). Identical because gRPC xDS servers require `xff_num_trusted_hops == 0` and empty `original_ip_detection_extensions` per xDS RBAC Support ([A41]). |

#### Portable UTC Timestamp Format Specifiers (`%START_TIME(FMT)%`)

`%START_TIME(FMT)%` MUST format the UTC start timestamp (clamped to Unix epoch `0` if pre-epoch) using the following closed, locale-independent specifier set:

| Specifier | Output | Example |
| :--- | :--- | :--- |
| `%Y` | 4-digit zero-padded year | `2026` |
| `%m` | 2-digit month (`01`–`12`) | `11` |
| `%d` | 2-digit day of month (`01`–`31`) | `09` |
| `%H` | 2-digit hour (`00`–`23`) | `19` |
| `%M` | 2-digit minute (`00`–`59`) | `15` |
| `%S` | 2-digit second (`00`–`59`) | `53` |
| `%s` | Whole seconds since Unix epoch (UTC) | `1794251753` |
| `%f` | 9-digit fractional second (nanoseconds, zero-padded) | `623456789` |
| `%1f` .. `%9f` | 1- to 9-digit fractional second (truncated toward zero, zero-padded; `%3f` = ms, `%6f` = µs) | `623` (`%3f`) |
| `%E3S`, `%E6S`, `%E9S` | 2-digit second with `.` and 3, 6, or 9 fractional digits (truncated toward zero) | `53.623` (`%E3S`) |
| `%%` | Literal `%` | `%` |

Any other `%`-specifier, a dangling trailing `%`, or any ASCII control character (`0x00`–`0x1F` or `0x7F`, including `\r`, `\n`, and `\0`) inside `FMT` MUST cause the `Listener` resource to be NACKed. All other literal characters inside `FMT` are emitted verbatim.

#### Header, Trailer, Binary (`-bin`), and Pseudo-Header Rules

All rules below apply identically to `%REQ%`/`%REQUEST_HEADER%`, `%RESP%`/`%RESPONSE_HEADER%`, and `%TRAILER%`/`%RESPONSE_TRAILER%`:

* **Header-name validation**: `X` MUST be non-empty, at most one `?` is allowed, `Y` (if `?` is present) MUST be non-empty, and both `X` and `Y` MUST match `:?[0-9a-zA-Z._-]+` (gRPC header characters per `PROTOCOL-HTTP2.md` plus ASCII uppercase letters and optional leading `:`); otherwise the `Listener` resource MUST be NACKed.
* **Case-insensitive lookup**: Header and trailer names (`X`, `Y`) are normalized to ASCII lowercase before lookup (for example, `%REQ(USER-AGENT)%` matches `user-agent`).
* **Fallback (`X?Y`)**: If header `X` is absent, look up header `Y`. If both are absent, emit `"-"`. If the matched header (`X`, or `Y` on fallback) is present with an empty string value `""`, emit `""` (do not fall back to `Y` and do not emit `"-"`).
* **Multi-value headers**: When multiple values exist for the same key, join all values in wire arrival order (for request headers) or insertion order (for response headers and trailers) with a single comma `","` and no added spaces, matching xDS RBAC Support ([A41]).
* **Binary (`-bin`) metadata**: After ASCII lowercase normalization, for keys ending in `-bin`, encode each individual raw byte value using RFC 4648 standard Base64 with `=` padding **before** comma-joining and before `:MAX_LEN` truncation (standardized here for cross-language determinism).
* **Pseudo-headers and hop-by-hop headers**:
  * In `%REQ%` / `%REQUEST_HEADER%`, implementations MUST expose `:authority` (aliasing `host` to `:authority`, matching xDS RBAC Support ([A41])) and `:path`. The hop-by-hop `te` header MUST be treated as absent (evaluating to `"-"` and triggering `?Y` fallback).
  * Across `%REQ%`, `%RESP%`, and `%TRAILER%` (and their long aliases), **all `:`-prefixed names** other than `:authority` and `:path` in `%REQ%` / `%REQUEST_HEADER%` (including `:method`, `:scheme`, `:status`, and any unrecognized `:foo`) MUST be treated as absent (evaluating to `"-"` and triggering `?Y` fallback) for cross-language parity.
* **Response headers (`%RESP%` / `%RESPONSE_HEADER%`)**:
  * Trailers-Only responses MUST NOT populate `%RESP%`; their metadata appears exclusively in `%TRAILER%`.
  * Exposure of transport-synthesized response headers (`content-type`, `grpc-encoding`, `grpc-accept-encoding`) in `%RESP%` is implementation-defined.
* **Response trailers (`%TRAILER%` / `%RESPONSE_TRAILER%`)**:
  * When response trailers (including Trailers-Only) were sent, implementations MUST expose `grpc-status` (base-10 integer string), `grpc-message` (unencoded UTF-8 `Status` description; an empty description omits the wire trailer and therefore evaluates to `"-"` and triggers `?Y` fallback), and `grpc-status-details-bin` (Base64-encoded per `-bin` rules above when status details are present). On C++, `grpc-message` is percent-decoded from wire `GrpcMessageMetadata` (leaving malformed `%` sequences literal); Java and Go read the unencoded `Status` description directly without re-decoding.
  * When no response trailers (and no Trailers-Only response) were sent (for example, stream aborted before trailers, whether or not initial response headers were sent), `%TRAILER(grpc-status)%`, `%TRAILER(grpc-message)%`, and `%TRAILER(grpc-status-details-bin)%` MUST evaluate to `"-"`, while `%GRPC_STATUS%` still emits the stream termination status (for example, `Cancelled` / `1` on client abort).

#### Canonical gRPC Status Table

`%GRPC_STATUS[(X)]%` MUST format standard gRPC status codes using this exact table:

| `NUMBER` | `CAMEL_STRING` (default) | `SNAKE_STRING` |
| :--- | :--- | :--- |
| `0` | `OK` | `OK` |
| `1` | `Cancelled` | `CANCELLED` |
| `2` | `Unknown` | `UNKNOWN` |
| `3` | `InvalidArgument` | `INVALID_ARGUMENT` |
| `4` | `DeadlineExceeded` | `DEADLINE_EXCEEDED` |
| `5` | `NotFound` | `NOT_FOUND` |
| `6` | `AlreadyExists` | `ALREADY_EXISTS` |
| `7` | `PermissionDenied` | `PERMISSION_DENIED` |
| `8` | `ResourceExhausted` | `RESOURCE_EXHAUSTED` |
| `9` | `FailedPrecondition` | `FAILED_PRECONDITION` |
| `10` | `Aborted` | `ABORTED` |
| `11` | `OutOfRange` | `OUT_OF_RANGE` |
| `12` | `Unimplemented` | `UNIMPLEMENTED` |
| `13` | `Internal` | `INTERNAL` |
| `14` | `Unavailable` | `UNAVAILABLE` |
| `15` | `DataLoss` | `DATA_LOSS` |
| `16` | `Unauthenticated` | `UNAUTHENTICATED` |

Any non-standard numeric status code emits its base-10 decimal string in all three modes (`CAMEL_STRING`, `SNAKE_STRING`, and `NUMBER`), matching Envoy.

#### `%REQUESTED_SERVER_NAME%`, `%RESPONSE_CODE%`, and Byte Counts

* **`%REQUESTED_SERVER_NAME[(X[:Y])]%`**:
  * `SNI` is the TLS Server Name Indication from the downstream TLS handshake (present only when non-empty; absent on plaintext or non-TLS connections).
  * `HOST_VAL` is selected by `Y`: `HOST` and `ORIG_OR_HOST` (default) read `:authority` (the same post-filter value with pre-filter fallback as `%REQ(:authority)%`, present only when non-empty); `ORIG` is always absent in gRPC (no `x-envoy-original-host` header).
  * `SNI_ONLY` (default): emit `SNI` if present, else `"-"`.
  * `SNI_FIRST`: emit `SNI` if present, else `HOST_VAL` if present, else `"-"`.
  * `HOST_FIRST`: emit `HOST_VAL` if present, else `SNI` if present, else `"-"`.
* **`%RESPONSE_CODE%`**: Emits `"200"` if the server initiated HTTP/2 response headers or Trailers-Only headers on the stream, or `"0"` otherwise. Behavior during an exact concurrent race between client `RST_STREAM` and server close is implementation-defined.
* **`%BYTES_RECEIVED%` and `%BYTES_SENT%`**: Sum of compressed message payload bytes received from or sent to the client on the RPC stream (excluding the 5-byte gRPC message frame prefix), matching `grpc.server.call.rcvd_total_compressed_message_size` and `grpc.server.call.sent_total_compressed_message_size` in OpenTelemetry Metrics ([A66]).

### Per-RPC Capture Lifecycle and Tracer Architecture

Modeled on the `ServerCallTracer` plugin architecture defined in OpenTelemetry Metrics ([A66]), xDS server-side access logging defines an internal per-RPC call tracer concept (referred to below as `AccessLogCallTracer`). Implementations MAY name and structure internal classes idiomatically as long as the normative observable contract below holds. Because bidirectional streaming RPCs can invoke send and receive callbacks concurrently, per-RPC tracer state MUST be thread-safe.

#### Normative Observable Contract

1. **One record per server RPC per active logger**: Every server RPC arriving on a matched xDS `FilterChain` MUST format and enqueue one OTLP `LogRecord` to each active `OpenTelemetryAccessLogConfig` in `HttpConnectionManager.access_log` (in configured order) when the RPC completes, subject to the bounded-queue, 4 MiB message-size, and export-failure drop policies below.
2. **Coverage of early rejections**: Access logging MUST cover RPCs that fail before reaching an application handler, including xDS route-matching failures (`UNAVAILABLE`, such as missing Route Discovery Service (RDS), no matching route, or invalid route action, per xDS-Enabled Servers ([A36])), xDS HTTP filter denials (such as `ext_authz` ([A92]), Role-Based Access Control (RBAC) ([A41]), or nested composite filter rejections ([A103])), and unregistered or malformed service/method calls (`UNIMPLEMENTED`).
3. **Post-filter / pre-application request headers**: `%REQ%` / `%REQUEST_HEADER%` and `%PATH%` values MUST reflect request header additions, modifications, and removals applied by xDS HTTP filters (including filters inside composite filters ([A103])) that executed on the call, and MUST NOT be corrupted by subsequent application-level metadata mutations or concurrent access.
4. **Denying-filter mutations**: If an earlier xDS HTTP filter mutates request headers and allows the RPC to proceed, and a later filter denies the RPC, the earlier filter's mutations MUST appear in `%REQ%`. If a single filter mutates request headers and simultaneously denies the RPC, whether that denying filter's own mutations appear in `%REQ%` is implementation-defined.
5. **Non-blocking hot path**: Recording a log entry at RPC completion MUST NOT perform synchronous network I/O on the RPC execution thread.
6. **Independence from application OTel plugins**: Access logging operates independently of any application-configured OTel metrics plugin tracers ([A66]) so both can coexist on the same RPC without interference.

#### Common Tracer Call-Outs

For each incoming server RPC on an xDS-configured connection, the tracer receives five logical call-outs:

1. **Call start (transport / connection layer)**: Records the wall-clock start timestamp (`%START_TIME%`, `LogRecord.time_unix_nano`), monotonic start timestamp (`%DURATION%`), peer address and port (`%DOWNSTREAM_REMOTE_*%`), HTTP protocol (`%PROTOCOL%`), and TLS SNI (`%REQUESTED_SERVER_NAME%`). Also captures fallback pre-filter request headers (including `:authority` and `:path`) in case the call terminates before xDS HTTP filters run.
2. **Post-xDS-filter or mid-chain denial request headers**: Captures `%REQ%` / `%REQUEST_HEADER%` values (plus `:authority` and `:path`) immediately after the last xDS HTTP filter completes and before application interceptors or handlers receive request metadata, **and** captures the latest mutated request metadata produced by preceding allowing filter(s) whenever a mid-chain xDS HTTP filter denies the RPC.
3. **Message sent / received**: Accumulates compressed payload byte counts (`%BYTES_RECEIVED%`, `%BYTES_SENT%`) for incoming request messages and outgoing response messages, matching OpenTelemetry Metrics ([A66]).
4. **Response initial metadata sent**: Captures `%RESP%` / `%RESPONSE_HEADER%` values and records that HTTP/2 response headers were sent (`%RESPONSE_CODE% = "200"`).
5. **Call end (trailing metadata, status, and stream close)**: Captures `%TRAILER%` / `%RESPONSE_TRAILER%` values, final gRPC status (`%GRPC_STATUS%`, `%GRPC_STATUS_NUMBER%`), whether any response `HEADERS` frame (including Trailers-Only) was sent (`%RESPONSE_CODE%`), and total monotonic duration (`%DURATION%`). Evaluates each active logger's compiled templates and enqueues one OTLP `LogRecord` per active logger without blocking the RPC thread.

### OTLP Wire Mapping and Export Lifecycle

#### Normative OTLP Wire Contract

The custom `GrpcService` `LogRecordExporter` serializes each exported batch into an `opentelemetry.proto.collector.logs.v1.ExportLogsServiceRequest` containing one `ResourceLogs`, one `ScopeLogs`, and one or more `LogRecord` messages:

* **`Resource.attributes`**:
  * Unless `disable_builtin_labels` is `true`, populate built-in labels as OTLP `string_value` attributes when non-empty:
    * `log_name`: from `OpenTelemetryAccessLogConfig.log_name`
    * `zone_name`: from xDS bootstrap `node.locality.zone` (omitted if `node` or `locality` is absent)
    * `cluster_name`: from xDS bootstrap `node.cluster` (omitted if `node` is absent)
    * `node_name`: from xDS bootstrap `node.id` (omitted if `node` is absent)
  * Apply `OpenTelemetryAccessLogConfig.resource_attributes` on top, overriding any matching built-in keys with any configured `AnyValue` type (including explicit empty-string overrides). Deduplicate repeated keys in `resource_attributes` and nested `kvlist_value` maps using last-value-wins.
  * When the resulting `Resource` has no attributes (for example, when `disable_builtin_labels` is `true` and `resource_attributes` is empty, or all built-in labels are absent/empty and `resource_attributes` is empty), emit an empty `Resource{}` message (matching Envoy).
  * Default OTel SDK resource attributes (`service.name="unknown_service"`, `telemetry.sdk.*`, `OTEL_RESOURCE_ATTRIBUTES`, `OTEL_SERVICE_NAME`) MUST NOT be injected. Implementations SHOULD pre-build the static `opentelemetry.proto.resource.v1.Resource` protobuf once at LDS compile time and attach it directly inside the custom `LogRecordExporter` to avoid SDK `Resource` leakage and preserve full recursive `AnyValue` types identically across C++, Java, and Go.
* **`ScopeLogs.scope`**: Left **unset** (omitted on the wire), matching Envoy.
* **`ResourceLogs.schema_url` and `ScopeLogs.schema_url`**: Left unset (`""`).
* **`LogRecord`**:
  * `time_unix_nano`: RPC start timestamp in UTC nanoseconds since Unix epoch (clamped to `0` if before Unix epoch).
  * `observed_time_unix_nano`: Unset (`0`), matching Envoy. Custom exporters MUST leave this field `0` even if the OTel SDK auto-populates an observation timestamp.
  * `body`: Evaluated `AnyValue` from `OpenTelemetryAccessLogConfig.body` (deduplicating duplicate keys inside nested `kvlist_value` maps using last-value-wins). If `body` is unset or has `VALUE_NOT_SET`, `LogRecord.body` is left unset.
  * `attributes`: Evaluated `KeyValue` entries from `OpenTelemetryAccessLogConfig.attributes`, deduplicated by key (and within nested `kvlist_value` maps) using last-value-wins. Attribute order on the wire is unspecified.
  * All other `LogRecord` fields (`severity_number`, `severity_text`, `dropped_attributes_count`, `flags`, `trace_id`, `span_id`, `event_name`) MUST remain unset in this proposal.

#### Core OTel Logs SDK and Custom `GrpcService` Exporter

Each language pairs its core OTel Logs SDK (`BatchLogRecordProcessor`) with a custom gRPC `LogRecordExporter` that sends unary `/opentelemetry.proto.collector.logs.v1.LogsService/Export` RPCs over a `GrpcService` side channel created per xDS GrpcService Support ([A102]). Because only OTel's built-in OTLP gRPC exporters depend on gRPC—not the core Logs SDK—pairing the core Logs SDK with gRPC's custom exporter introduces zero circular dependencies.

* **Dependency footprint**: Adding xDS OTLP access logging introduces a direct dependency on each language's core OTel Logs SDK (`opentelemetry-cpp //sdk/src/logs`, `io.opentelemetry:opentelemetry-sdk-logs`, `go.opentelemetry.io/otel/sdk/log`) and OTLP logs protobuf definitions in xDS server builds.
* **Isolation from application OTel plugins and environment variables**: The xDS access-logging `LoggerProvider` sink is owned internally by gRPC and MUST NOT share state with application-configured OTel metrics plugins ([A66]). Implementations MUST configure all `BatchLogRecordProcessor` options explicitly in code and disable default SDK attribute count, length, and depth limits (for example, the 128-attribute limit) so `OTEL_BLRP_*` (Batch Log Record Processor), `OTEL_LOGRECORD_*`, `OTEL_ATTRIBUTE_*`, and `OTEL_RESOURCE_*` environment variables do not alter xDS-configured behavior.
* **Root/background emit context**: Emit calls into the OTel Logs SDK and outbound `LogsService/Export` RPCs MUST use an empty/root background context rather than inheriting the incoming data-plane RPC context, preventing ambient trace context (`trace_id`/`span_id`) from leaking into `LogRecord`s or attaching export RPCs to incoming RPC spans. Custom exporters MUST also omit `trace_id`, `span_id`, and `flags` in this proposal.

#### Mapping `buffer_flush_interval`, `buffer_size_bytes`, and Message Size Limits

Because OTel Logs SDK batch processors bound queues and batches by record count rather than byte size, xDS buffer parameters and message limits map normatively as follows:

* **`buffer_flush_interval` (default `1s`)**: Maps to the `BatchLogRecordProcessor` `schedule_delay`. Sub-millisecond positive values MUST be rounded up (`ceil`) to `1ms` (preventing `0ms` busy-spin loops); values exceeding `24h` (`86,400s`) MUST be clamped to `24h` so monotonic `now + schedule_delay` arithmetic cannot overflow signed 64-bit nanoseconds.
* **`buffer_size_bytes` (default `16384` bytes, 16 KiB)**:
  * Implementations MUST always use the async `BatchLogRecordProcessor` (MUST NOT use `SimpleLogRecordProcessor` / `SimpleProcessor`) so the RPC execution thread never performs synchronous network I/O.
  * When `buffer_size_bytes == 0`: Implementations MUST configure `BatchLogRecordProcessor` with `max_export_batch_size = 1` so every emitted record wakes the background export worker immediately.
  * When `buffer_size_bytes > 0`: Implementations MUST configure `max_export_batch_size = clamp(floor(buffer_size_bytes / 256), 1, 2048)` using unsigned 32-bit arithmetic (for example, `buffer_size_bytes >>> 8` in Java).
* **Queue capacity (`max_queue_size`)**: Implementations MUST set `max_queue_size = 2048` (matching the OTel Logs SDK specification default `OTEL_BLRP_MAX_QUEUE_SIZE`). When the queue is full, overflow follows the SDK's non-blocking drop policy (drop-newest in C++ and Java; drop-oldest in Go) without blocking RPCs.
* **4 MiB message limit & batch splitting**: `4 MiB` (`4,194,304` bytes) is the standard gRPC server/collector default max receive message size.
  * **Pre-enqueue single-record guard**: If an evaluated single `LogRecord`'s payload (plus static `ResourceLogs`/`Resource`/`ScopeLogs` envelope estimate) already exceeds `4 MiB`, implementations MUST drop that record before enqueueing into the SDK queue and SHOULD emit a rate-limited warning log.
  * **Export-time exact check and splitting**: Inside `LogRecordExporter.Export()`, if a single serialized `LogRecord` plus envelope exceeds `4 MiB`, the exporter MUST drop that record immediately and SHOULD emit a rate-limited warning log. The exporter MUST NOT send an empty `ExportLogsServiceRequest` (for example, if dropping oversized records empties the batch). If a multi-record batch exceeds `4 MiB`, the exporter MUST split it into smaller sequential unary `Export` calls that each fit within `4 MiB`. On any non-`OK` gRPC status during a split batch, the exporter MUST abort and drop all remaining splits of that batch immediately.

#### Export Deadlines, `GrpcService` Metadata, Failure Handling, and Diagnostics

* **`GrpcService` credentials and metadata**: Every unary `LogsService/Export` RPC MUST use the side channel's `GrpcService` channel/call credentials and attach any effective `GrpcService` `initial_metadata`, which is ignored from untrusted xDS servers per xDS GrpcService Support ([A102]).
* **Export RPC deadline**: Define `effective_rpc_timeout = min(GrpcService.timeout, 24h)` when `GrpcService.timeout` is set per xDS GrpcService Support ([A102]), or `30s` otherwise (matching the OTel Logs SDK default export timeout while preventing signed 64-bit nanosecond overflow on very large `Duration`s). The custom exporter MUST enforce `effective_rpc_timeout` per individual unary `LogsService/Export` RPC (further bounded by `BeginShutdown`/`Abort` below). Implementations MUST disable or maximize the OTel SDK's batch-wide wrapper export timeout so healthy multi-split batches are never prematurely canceled and `Export()` is never invoked concurrently.
* **`wait_for_ready`**: Implementations MUST use gRPC's default fail-fast behavior (`wait_for_ready = false`) on all export RPCs—including single-endpoint and UDS collectors—so a crashed or restarting collector in `TRANSIENT_FAILURE` fails promptly instead of blocking the export worker until timeout.
* **Failure and partial-rejection policy (Envoy parity)**: On any non-`OK` gRPC status (including `DEADLINE_EXCEEDED`) or `ExportLogsServiceResponse` with `partial_success.rejected_log_records > 0`, implementations MUST drop the failed or rejected records without retrying or re-queuing them in the exporter. Channel-level retries configured via the `GrpcService` side channel's service config continue to apply normally.
* **Diagnostic logs**:
  * Implementations SHOULD emit a config-time warning at LDS validation time (not per RPC), at most once per LDS `Listener` update, for security/audit-impacting ignored configs: `AccessLog.filter` on an active `OpenTelemetryAccessLogConfig` (filtering bypassed, logging 100% of RPCs) and ignored `AccessLog` entries (unsupported `typed_config`, `http_service`, or `common_config`, resulting in an audit blind spot where no logs are emitted).
  * Implementations SHOULD emit rate-limited warning/error logs whenever `LogsService/Export` fails, a >4 MiB single record is dropped (pre-enqueue or at export), `ExportLogsServiceResponse` contains `partial_success.rejected_log_records > 0`, or `partial_success.error_message` is non-empty even when `rejected_log_records == 0`.
  * Implementations SHOULD emit rate-limited warnings on queue-full drops where surfaced by the underlying OTel Logs SDK.

#### Dynamic LDS Updates, Channel Sharing, and Graceful Shutdown

* **`GrpcService` side-channel sharing**: Implementations MUST cache and share ref-counted `GrpcService` side channels across `AccessLog` entries, `FilterChain`s, and LDS updates, keyed by target URI and effective channel credentials (plus call credentials if bound at channel creation, matching xDS GrpcService Support ([A102])).
* **LDS configuration updates**:
  * Aligned with xDS-Enabled Servers ([A36]), LDS updates trigger graceful connection draining (default 10-minute grace period): existing connections remain bound to their matched `FilterChain` and ref-counted `LoggerProvider` sinks until drained, while **new connections** match the updated `FilterChain` and use the updated logger configuration.
  * Implementations MUST NOT instantiate `LoggerProvider` sinks for unactivated pending-RDS LDS updates (LDS updates waiting on an RDS `RouteConfiguration` before activating per xDS-Enabled Servers ([A36])), or MUST shut them down cleanly if superseded before activation.
  * When an LDS update leaves an `OpenTelemetryAccessLogConfig`'s resolved effective sink parameters unchanged—resolved effective `GrpcService` (target URI, effective credentials, `timeout`, effective `initial_metadata`), resolved `Resource` attributes, `buffer_flush_interval`, and `buffer_size_bytes`—implementations SHOULD reuse the existing `LoggerProvider` sink across `FilterChain`s and LDS updates to avoid flushing and recreating processors on unrelated LDS pushes.
  * Sink shutdown triggers **only** when a replaced or removed sink's last reference drops after draining connections and active RPCs finish (including during LDS updates and `"not serving"` transitions per xDS-Enabled Servers ([A36])). Implementations MUST call `BeginShutdown(now + 5s)`, shut down that `LoggerProvider` sink asynchronously **off the xDS callback thread**, and release its `GrpcService` side-channel reference only after `LoggerProvider` shutdown completes.
* **Exporter shutdown and cancellation contract**: Every custom `GrpcService` `LogRecordExporter` MUST implement thread-safe `BeginShutdown(deadline)` and `Abort()` operations:
  * `BeginShutdown(deadline)` MUST cap new export RPC deadlines to `min(effective_rpc_timeout, remaining_shutdown_budget)`, actively cancel any in-flight unary `LogsService/Export` RPC when `deadline` expires, and fail/drop each subsequent `Export()` call in O(1) without network I/O after `deadline` expires so SDK drain loops complete promptly. If called again while shutdown is already in progress, `BeginShutdown(deadline)` MUST tighten (never extend) the active shutdown deadline to `min(existing_deadline, deadline)`, rescheduling the cancellation timer or canceling any in-flight RPC immediately if `deadline` is already expired; after `Abort()`, `BeginShutdown(deadline)` MUST be a no-op.
  * `Abort()` MUST be idempotent, supersede any in-progress `BeginShutdown(deadline)`, immediately cancel any in-flight unary `LogsService/Export` RPC and deadline timer, and immediately fail/drop all subsequent `Export()` calls so forced shutdown exits without blocking or leaking background workers.
  * `Export()` MUST check shutdown/aborted state and register its active-call handle atomically under the same synchronization primitive so a concurrent `Export()` cannot slip past `Abort()` or an expired `BeginShutdown(deadline)`.
* **Graceful and forced server shutdown**:
  * On graceful server shutdown (after active RPCs finish draining), implementations MUST call `BeginShutdown(deadline)` and shut down all active and draining `LoggerProvider` sinks within a shared total flush budget of `min(remaining_caller_shutdown_time, 5s)` across all sinks (default `5s` if caller provides no deadline; skip flushing via `Abort()` if caller deadline is already expired).
  * On forced/immediate server shutdown (such as `shutdownNow()` in Java or `Stop()` in Go), implementations MUST call `Abort()` and shut down `LoggerProvider` sinks without blocking on network I/O or leaking worker threads/goroutines.

### Security Considerations, Risks, and Limits

* **Collector authorization and header exfiltration**: Sending `%REQ%`, `%RESP%`, or `%TRAILER%` attributes (such as `authorization` or `cookie`) to an attacker-controlled collector leaks RPC credentials and user data. Following xDS GrpcService Support ([A102]), when the xDS server does not have `trusted_xds_server` in the bootstrap config, gRPC restricts collectors strictly to the bootstrap `allowed_grpc_services` allowlist, ignores `GrpcService` credentials in favor of allowlist credentials, and ignores `initial_metadata`. Deployments that enable untrusted xDS servers with `allowed_grpc_services` should treat listed collectors as authorized to receive any header configured by the control plane.
* **Ignored `AccessLog.filter` amplification risk**: Because `AccessLog.filter` is ignored in this proposal, a shared Envoy+gRPC configuration that attaches an error-only or sampled filter will log 100% of gRPC server RPCs. Operators sharing filtered Envoy configs with gRPC servers should account for full-traffic log volume on the collector until `AccessLog.filter` support is added.
* **Bounded memory, single-record drops, and worker scaling**: Sharing ref-counted `GrpcService` side channels across `FilterChain`s and reusing unchanged `LoggerProvider` sinks across `FilterChain`s and LDS updates limits connection and worker proliferation. Bounding each processor queue to `2048` records and dropping >4 MiB single records pre-enqueue bounds per-sink memory usage and mitigates Out-Of-Memory (OOM) risk. Each distinct active or draining `LoggerProvider` sink spawns one background worker thread or goroutine, so worker count scales linearly with the number of distinct logger configurations across active `FilterChain`s and draining LDS generations.
* **Collector self-logging loops**: If a server logs to a collector hosted inside the same xDS-managed process, operators should not attach access logging to the collector's own listener (or should run the collector on a non-xDS listener). Outbound export RPCs use a fresh background context and fail fast (`wait_for_ready = false`).

### Temporary environment variable protection

During initial implementation and cross-language interop testing, this feature MUST be guarded by the temporary environment variable `GRPC_EXPERIMENTAL_XDS_OTEL_ACCESS_LOG` (default `false`). Implementations MUST parse it case-insensitively as `"true"` at process/library initialization (consistent with other gRPC experimental environment variables, and also readable as a Java system property via `GrpcUtil.getFlag`, gRPC Java's internal flag helper). When unset or not `"true"`, xDS servers MUST ignore `HttpConnectionManager.access_log` completely. Per xDS GrpcService Support ([A102]), reading `allowed_grpc_services` in the xDS bootstrap config MUST be enabled whenever `GRPC_EXPERIMENTAL_XDS_OTEL_ACCESS_LOG` (or any other feature flag depending on `GrpcService` support) is enabled. This environment variable will be removed once the feature is implemented and verified across C++, Java, and Go.

## Rationale

### Core OTel Logs SDK + Custom Exporter vs. Direct OTLP Protobuf Batching

Envoy serializes `ExportLogsServiceRequest` protobufs directly with a custom batcher and flush timer instead of using an OTel SDK. Building a custom batcher in each gRPC language would allow exact byte-threshold flushing and concurrent in-flight exports without an SDK dependency. We chose to reuse each language's core OTel Logs SDK (`BatchLogRecordProcessor`) paired with gRPC's own custom `GrpcService` `LogRecordExporter` to avoid re-implementing bounded queues, flush scheduling, and graceful shutdown draining across C++, Java, and Go. Writing our own exporter avoids OTel's built-in OTLP gRPC exporters (and C++'s `otlp_recordable`), introducing zero circular dependencies. SDK constraints (`buffer_size_bytes` record-count estimation, `buffer_size_bytes == 0` via `max_export_batch_size = 1`, `24h` schedule-delay clamping, static `Resource` protobuf construction, disabling 128-attribute limits and `OTEL_*` environment variables, zeroing `observed_time_unix_nano`, and exporter `BeginShutdown`/`Abort` cancellation) are explicitly addressed in this specification.

### Independent OTel SDK Instance vs. Application OTel Metrics Plugin

Because xDS access logging is pushed dynamically by the control plane without application configuration, the service owner may not configure an OTel metrics plugin ([A66]). Owning an internal `LoggerProvider` sink keeps xDS access logging decoupled from application telemetry plugins and requires no application code changes.

### Leaving `ScopeLogs.scope` Unset and Omitting Empty Built-In Labels

Leaving `ScopeLogs.scope` unset matches Envoy's OTLP access logger and avoids leaking `log_name` into `InstrumentationScope` when `disable_builtin_labels` is `true`. Omitting empty built-in labels avoids emitting empty-string noise when bootstrap `node` fields are absent, while still allowing `resource_attributes` to override any key explicitly.

### Dropping Deprecated `common_config`

`OpenTelemetryAccessLogConfig.common_config` is deprecated in Envoy's v3 API in favor of top-level `grpc_service`, `log_name`, `buffer_flush_interval`, and `buffer_size_bytes`. Following xDS GrpcService Support ([A102]) and xDS Composite Filter ([A103]), this proposal supports only the non-deprecated top-level fields.

### Ignoring `AccessLog.filter` and Unknown `AccessLog.typed_config` Types

Evaluating all `AccessLogFilter` variants in `accesslog.proto` and non-OTel access logger extensions is outside the scope of this proposal. Because `AccessLog` has no `is_optional` field, NACKing non-OTel `typed_config` entries or `AccessLog.filter` would break deployments sharing `Listener` configs between Envoy and gRPC. Ignoring non-OTel `typed_config` entries (with a warning) and ignoring `AccessLog.filter` (logging all RPCs) allows shared control planes to roll out incrementally while documenting the log-volume trade-off for filtered configs.

### Accepting Unknown Substitution Formatters as `"-"` vs. Envoy NACK

Envoy NACKs any access log config containing an unrecognized `%COMMAND%` operator. Maintaining a full Envoy command allowlist across gRPC languages would create cross-language drift and break forward compatibility as formatters are added incrementally. Accepting syntactically valid unknown or deferred operators as `"-"` enables gradual rollout while still NACKing malformed templates and bad arguments on supported operators.

### Comma-Joined Multi-Value Headers and Code-Point `:MAX_LEN` Truncation

Envoy's `%REQ%` returns only the first header value and truncates `:MAX_LEN` by raw bytes. We chose comma-joining (no spaces) to align with xDS RBAC Support ([A41]) across gRPC xDS features, and Unicode code-point truncation so C++, Java, and Go never split multi-byte UTF-8 sequences into invalid proto3 strings.

### Compressed Message Payload Bytes vs. HTTP/2 DATA Body Bytes

Envoy's `%BYTES_RECEIVED%` and `%BYTES_SENT%` count HTTP/2 DATA body bytes (compressed payload plus the 5-byte gRPC message frame prefix), while uncompressed payload bytes do not reflect wire traffic. We chose compressed message payload bytes to match gRPC's existing OpenTelemetry metrics ([A66]), keeping per-RPC byte accounting consistent between access logs and metrics across C++, Java, and Go.

### Server-Only Access Logging

Server RPCs execute a single filter chain, making post-`ext_authz` request header capture tractable. Client-side retries, hedging, and metadata mutability across attempts complicate header capture without clear demand, so client-side `ApiListener` access logging is out of scope.

### Behavioral Header Contract vs. Prescribing One Internal Mechanism

C++, Java, and Go have different metadata ownership and concurrency models. Specifying the normative observable contract (post-xDS-filter, pre-application capture plus early-rejection coverage) lets each language use an idiomatic implementation without cross-language API friction.

### No Access-Log Exporter Metrics in This Proposal

Adding formal OTel exporter metrics expands initial scope and requires cross-language metric naming and interop testing. Rate-limited diagnostic logs provide initial operational visibility, and formal metrics can be added in a follow-up gRFC.
