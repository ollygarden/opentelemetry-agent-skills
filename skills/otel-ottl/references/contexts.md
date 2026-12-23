# OTTL Contexts Reference

Context paths and enums for collector-contrib **v0.167.0**. Higher-level contexts are reachable from lower ones (a span statement can read `resource.attributes`); the reverse is not true. Always pick the most specific context for the work — using `datapoint` to set metric-point attributes is much cheaper than walking through `metric.data_points` from the metric context.

OTTL's traces, metrics, and logs signals are stable since v0.164.0 (beta before), and profiles are in development in v0.167.0 ([v0.167.0 README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/pkg/ottl/README.md)).

## Contents

- [Context hierarchy](#context-hierarchy)
- [Resource](#resource-context), [scope](#scope-instrumentation-scope-context), [span](#span-context), and [span event](#span-event-context)
- [Metric](#metric-context), [data point](#datapoint-context), and [exemplar](#exemplar-context-v0156)
- [Log](#log-context), [profile](#profile-context-development-v0124), and [profile sample](#profile-sample-context-development-v0132)
- [Collector request metadata](#otelcol-context-v0147-always-available-since-v0161)
- [Enums](#enums)

## Context hierarchy

```
Resource
  └── Scope (instrumentation library)
      ├── Span → Span Event
      ├── Metric → DataPoint → Exemplar
      ├── Log
      └── Profile → Profile Sample

OTelCol (Collector request/client metadata; read-only)
```

## Resource context

```ottl
resource.attributes                    # map
resource.attributes["service.name"]
resource.dropped_attributes_count
resource.schema_url
resource.cache                         # transformation-scope scratchpad
resource.cache["key"]
```

```ottl
set(resource.attributes["environment"], "production")
    where resource.attributes["environment"] == nil

set(resource.attributes["service.name"],
    ToLowerCase(resource.attributes["service.name"]))
```

## Scope (instrumentation scope) context

```ottl
scope.name
scope.version
scope.attributes
scope.attributes["key"]
scope.dropped_attributes_count
scope.schema_url
scope.cache
scope.cache["key"]
```

```ottl
where not IsMatch(scope.name, "opentelemetry-.*")

set(scope.attributes["quality"], "manual")
    where scope.name == "manual-instrumentation"
```

> Older configs may use `instrumentation_scope.*`. The current canonical prefix is `scope.*`.

## Span context

### Identity & relationships
```ottl
span.trace_id                    # bytes
span.trace_id.string             # hex string
span.span_id                     # bytes
span.span_id.string              # hex string
span.parent_span_id              # bytes
span.parent_span_id.string       # hex string
span.flags                       # W3C trace flags, uint32 (v0.145+)
span.trace_state                 # W3C trace state
span.trace_state["key"]
```

### Metadata
```ottl
span.name
span.kind                        # int64
span.kind.string                 # "Server" | "Client" | "Internal" | …
span.status                      # status object
span.status.code                 # int64 (use STATUS_CODE_* enums)
span.status.message              # string
```

### Timing
```ottl
span.start_time_unix_nano        # int64
span.end_time_unix_nano          # int64
span.start_time                  # time.Time
span.end_time                    # time.Time
```

### Data
```ottl
span.attributes
span.attributes["http.method"]
span.events                      # collection
span.links                       # collection
span.dropped_attributes_count
span.dropped_events_count
span.dropped_links_count
span.cache["key"]                # transformation cache
```

### Examples
```ottl
# Duration in ms
set(span.attributes["duration_ms"],
    (span.end_time_unix_nano - span.start_time_unix_nano) / 1000000)

# Mark errored HTTP spans
set(span.status.code, STATUS_CODE_ERROR)
    where IsInt(span.attributes["http.status_code"])
      and Int(span.attributes["http.status_code"]) >= 400

# Identify root spans (preferred form, since v0.142 SpanID accepts hex strings too)
set(span.attributes["is_root"], true)
    where IsRootSpan()

# Latency-and-kind sampling decision
set(span.attributes["sampled"], true)
    where span.kind == SPAN_KIND_SERVER
      and (span.status.code == STATUS_CODE_ERROR
           or (span.end_time_unix_nano - span.start_time_unix_nano) > 1000000000)
```

## Span Event context

```ottl
spanevent.name
spanevent.time_unix_nano
spanevent.time                       # time.Time
spanevent.attributes
spanevent.attributes["key"]
spanevent.dropped_attributes_count
spanevent.event_index                # 0-based position within span (v0.120+)
spanevent.cache["key"]
# Span fields are reachable: span.name, span.attributes, …
```

```ottl
where spanevent.name == "exception"

set(spanevent.attributes["span.name"], span.name)

set(spanevent.attributes["error.message"], "REDACTED")
    where IsMatch(spanevent.attributes["error.message"], ".*password.*")
```

> Older configs may use `span_event.*`. The current path prefix is `spanevent.*`.

## Metric context

```ottl
metric.name
metric.description
metric.unit
metric.type                          # int64 (use METRIC_DATA_TYPE_* enums)
metric.aggregation_temporality       # int64
metric.is_monotonic                  # bool
metric.data_points                   # collection
metric.metadata                       # metadata carried by the metric
```

```ottl
# Normalize metric names to safe characters
replace_pattern(metric.name, "[^a-zA-Z0-9_]", "_")

# Normalize legacy units
set(metric.unit, "s") where metric.unit == "seconds"
set(metric.unit, "B") where metric.unit == "bytes"

# Filter by type
where metric.type == METRIC_DATA_TYPE_GAUGE
```

## DataPoint context

```ottl
datapoint.start_time_unix_nano
datapoint.time_unix_nano
datapoint.start_time                 # time.Time
datapoint.time                       # time.Time
datapoint.value_double
datapoint.value_int
datapoint.attributes
datapoint.attributes["key"]
datapoint.flags
datapoint.exemplars                  # collection
# Metric, scope, resource paths are reachable.
```

```ottl
set(datapoint.attributes["value_range"], "high")
    where datapoint.value_double > 1000

# Rename an attribute
set(datapoint.attributes["host.name"], datapoint.attributes["hostname"])
    where datapoint.attributes["hostname"] != nil
delete_key(datapoint.attributes, "hostname")
```

## Exemplar context (v0.156+)

Individual metric exemplars. Available only in the `transform` processor's `metric_statements` (the `filter` processor does not expose it). Reachable up through `datapoint.*`, `metric.*`, `scope`, and `resource`.

```ottl
exemplar.time_unix_nano
exemplar.time                        # time.Time
exemplar.double_value
exemplar.int_value
exemplar.trace_id / exemplar.trace_id.string
exemplar.span_id  / exemplar.span_id.string
exemplar.filtered_attributes         # map
exemplar.filtered_attributes["key"]
exemplar.cache["key"]
# datapoint.*, metric.*, scope, resource paths are reachable.
```

```ottl
# Redact a filtered attribute carried on exemplars
delete_matching_keys(exemplar.filtered_attributes, "(?i).*(token|secret).*")
```

## Log context

```ottl
log.time_unix_nano
log.observed_time_unix_nano
log.time                             # time.Time
log.observed_time                    # time.Time
log.severity_number                  # int64 (use SEVERITY_NUMBER_* enums)
log.severity_text
log.body                             # any type
log.body.string                      # body coerced to string
log.body["key"]                      # if body is a map
log.body[0]                          # if body is a list
log.attributes
log.attributes["key"]
log.dropped_attributes_count
log.flags
log.trace_id / log.trace_id.string
log.span_id  / log.span_id.string
log.event_name                       # for event-shaped logs
```

Since v0.159, OTTL compares `pcommon.Value` paths such as `log.body` by their underlying type.
Primitive values support the normal comparison operators, including numeric comparison between
integer and double values. Maps and slices support equality and inequality only; incompatible
types compare unequal.

```ottl
# Parse JSON body into structured attributes
set(log.attributes, ParseJSON(log.body.string))
    where IsString(log.body) and IsMatch(log.body.string, "(?s)^\\s*\\{.*\\}\\s*$")

# Normalize severity text
set(log.severity_text, "ERROR")
    where log.severity_number >= SEVERITY_NUMBER_ERROR

# Trace correlation flag
set(log.attributes["has_trace"], true)
    where log.trace_id.string != "00000000000000000000000000000000"

# Body-level redaction
set(log.body, "REDACTED")
    where IsMatch(log.body.string, ".*(password|secret|token).*")
```

## Profile context (Development, v0.124+)

Since v0.162, the profile and profile-sample contexts are documented under upstream `pkg/ottl/contexts/xprofile/`, outside OTTL's stability guarantees; their paths are unchanged.

```ottl
profile.profile_id
profile.profile_id.string
profile.attributes
profile.attributes["key"]
profile.dropped_attributes_count
profile.time_unix_nano
profile.time                          # time.Time
profile.duration_unix_nano
profile.duration
profile.sample_type
profile.sample_type.type
profile.sample_type.unit
profile.sample
profile.period_type
profile.period_type.type
profile.period_type.unit
profile.period
profile.attribute_indices
profile.original_payload_format
profile.original_payload              # []byte
cache["key"]
```

## Profile Sample context (Development, v0.132+)

```ottl
profilesample.values                  # []int64
profilesample.attributes
profilesample.attributes["key"]
profilesample.link_index
profilesample.timestamps_unix_nano    # []int64
profilesample.timestamps              # []time.Time
profilesample.attribute_indices
cache["key"]
```

## OTelCol context (v0.147+, always available since v0.161)

The `otelcol` context exposes Collector-side client and request data that is not part of the telemetry payload. It is read-only. Its `ottl.contexts.enableOTelColContext` gate became stable in v0.161 and was removed in v0.162. In v0.156, the routing connector deprecated its old `request` context in favor of these paths. OTLP receivers must set `include_metadata: true` for request metadata to reach downstream routing. HTTP/client key spelling may retain its form; gRPC keys are lowercase.

```ottl
otelcol.client.addr
otelcol.client.metadata["X-Tenant-Id"][0]   # first HTTP/client metadata value
otelcol.client.auth.attributes["subject"]   # auth extension attributes
otelcol.grpc.metadata["x-tenant-id"][0]     # incoming gRPC metadata value
```

Prefer `otelcol.*` paths for routing/filtering conditions. In the `filter` processor, when the context is inferred, a condition that uses only `otelcol.*` paths infers the unsupported `otelcol` context and fails validation (v0.167.0); set an explicit context in an advanced group (for example `context: log`) or combine it with a path from the signal's context, such as `log.*`. If copying values into telemetry, only copy allowlisted, non-sensitive keys; metadata often includes authorization headers, cookies, or API keys. With routing `error_mode: ignore`, an evaluation error goes to `default_pipelines`; without that fallback it is dropped.

## Enums

### Span kind
```ottl
SPAN_KIND_UNSPECIFIED  # 0
SPAN_KIND_INTERNAL     # 1
SPAN_KIND_SERVER       # 2
SPAN_KIND_CLIENT       # 3
SPAN_KIND_PRODUCER     # 4
SPAN_KIND_CONSUMER     # 5
```

### Span status
```ottl
STATUS_CODE_UNSET  # 0
STATUS_CODE_OK     # 1
STATUS_CODE_ERROR  # 2
```

### Log severity
```ottl
SEVERITY_NUMBER_UNSPECIFIED  # 0
SEVERITY_NUMBER_TRACE        # 1-4
SEVERITY_NUMBER_DEBUG        # 5-8
SEVERITY_NUMBER_INFO         # 9-12
SEVERITY_NUMBER_WARN         # 13-16
SEVERITY_NUMBER_ERROR        # 17-20
SEVERITY_NUMBER_FATAL        # 21-24
```

### Metric aggregation temporality
```ottl
AGGREGATION_TEMPORALITY_UNSPECIFIED  # 0
AGGREGATION_TEMPORALITY_DELTA        # 1
AGGREGATION_TEMPORALITY_CUMULATIVE   # 2
```

### Metric data type
```ottl
METRIC_DATA_TYPE_NONE                  # 0
METRIC_DATA_TYPE_GAUGE                 # 1
METRIC_DATA_TYPE_SUM                   # 2
METRIC_DATA_TYPE_HISTOGRAM             # 3
METRIC_DATA_TYPE_EXPONENTIAL_HISTOGRAM # 4
METRIC_DATA_TYPE_SUMMARY               # 5
```
