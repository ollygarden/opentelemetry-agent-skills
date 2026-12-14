# OpenTelemetry Go API

**Module**: `go.opentelemetry.io/otel`

## Import Paths
```go
import (
    "go.opentelemetry.io/otel"                    // Global API
    "go.opentelemetry.io/otel/trace"              // Tracing API
    "go.opentelemetry.io/otel/metric"             // Metrics API
    "go.opentelemetry.io/otel/log"                // Logs API (stable v1.x since v1.47.0)
    "go.opentelemetry.io/otel/attribute"          // Attributes
    "go.opentelemetry.io/otel/codes"              // Status codes
    "go.opentelemetry.io/otel/propagation"        // Context propagation
    "go.opentelemetry.io/otel/baggage"            // Baggage API
)
```

## Global API Access

### Provider Registration
```go
// Set global providers (typically in main())
otel.SetTracerProvider(tracerProvider)
otel.SetMeterProvider(meterProvider)
otel.SetLoggerProvider(loggerProvider) // v1.47.0+; replaces deprecated otel/log/global
otel.SetTextMapPropagator(propagator)

// Get providers from global
tp := otel.GetTracerProvider()
mp := otel.GetMeterProvider()
lp := otel.GetLoggerProvider()
```

### Convenience Accessors
```go
// Get a tracer from the global TracerProvider
tracer := otel.Tracer("github.com/user/pkg")

// Get a meter from the global MeterProvider
meter := otel.Meter("github.com/user/pkg")

// Get a logger from the global LoggerProvider (v1.47.0+)
logger := otel.Logger("github.com/user/pkg")
```

### Error Handling
```go
// Set global error handler
otel.SetErrorHandler(otel.ErrorHandlerFunc(func(err error) {
    // Log or handle errors
}))
```

## Tracing API

### Core Types
```go
trace.TracerProvider    // Creates Tracers
trace.Tracer           // Creates Spans
trace.Span             // Represents a unit of work
trace.SpanContext      // Immutable span identifier
trace.TraceID          // [16]byte unique trace identifier
trace.SpanID           // [8]byte unique span identifier
```

### Creating Tracers and Spans
```go
// Get tracer (use import path as name)
tracer := otel.Tracer("github.com/user/pkg")

// Start span with automatic context propagation
ctx, span := tracer.Start(ctx, "verb object",
    trace.WithAttributes(
        attribute.String("key", "value"),
    ),
    trace.WithSpanKind(trace.SpanKindServer),
)
defer span.End()

// Add attributes during execution
span.SetAttributes(attribute.Int64("items.count", 42))

// Set status on error
if err != nil {
    span.SetStatus(codes.Error, err.Error())
}
```

### Span Options
```go
trace.WithAttributes(attrs...)      // Initial attributes
trace.WithSpanKind(kind)            // Server, Client, Producer, Consumer, Internal
trace.WithNewRoot()                 // Start new trace
trace.WithLinks(links...)           // Link to other spans
```

### Context Utilities
```go
// Extract span from context
span := trace.SpanFromContext(ctx)

// Get current span context
sc := span.SpanContext()
traceID := sc.TraceID()
spanID := sc.SpanID()
```

## Metrics API

### Core Types
```go
metric.MeterProvider    // Creates Meters
metric.Meter           // Creates Instruments
// Synchronous instruments
metric.Int64Counter
metric.Float64Counter
metric.Int64UpDownCounter
metric.Float64UpDownCounter
metric.Int64Histogram
metric.Float64Histogram
metric.Int64Gauge
metric.Float64Gauge
// Asynchronous instruments (callbacks)
metric.Int64ObservableCounter
metric.Float64ObservableCounter
metric.Int64ObservableUpDownCounter
metric.Float64ObservableUpDownCounter
metric.Int64ObservableGauge
metric.Float64ObservableGauge
```

### Creating Meters and Instruments
```go
// Get meter (use import path as name)
meter := otel.Meter("github.com/user/pkg")

// Counter - monotonic sum
counter, _ := meter.Int64Counter("requests.total",
    metric.WithDescription("Total requests"),
    metric.WithUnit("1"),
)
counter.Add(ctx, 1,
    metric.WithAttributes(attribute.String("method", "GET")))

// UpDownCounter - non-monotonic sum
updown, _ := meter.Int64UpDownCounter("queue.size")
updown.Add(ctx, -1)

// Histogram - distribution of values
histogram, _ := meter.Float64Histogram("request.duration",
    metric.WithUnit("ms"),
)
histogram.Record(ctx, 123.45)

// Gauge - current value
gauge, _ := meter.Float64Gauge("cpu.usage",
    metric.WithUnit("%"),
)
gauge.Record(ctx, 75.5)

// Observable (async) gauge with callback
_, _ = meter.Int64ObservableGauge("memory.usage",
    metric.WithInt64Callback(func(ctx context.Context, o metric.Int64Observer) error {
        o.Observe(getCurrentMemory())
        return nil
    }),
)

// Check if an instrument is enabled before expensive operations (v1.40.0+)
// Available on all synchronous instruments: Counter, UpDownCounter, Histogram, Gauge
if counter.Enabled(ctx) {
    // Only compute expensive value if the instrument will record
    value := computeExpensiveMetric()
    counter.Add(ctx, value, metric.WithAttributes(attribute.String("method", "GET")))
}
```

## Attributes

### Creating Attributes
```go
// Typed attribute constructors
attribute.String("key", "value")
attribute.Int64("count", 42)
attribute.Float64("ratio", 0.95)
attribute.Bool("enabled", true)
attribute.StringSlice("tags", []string{"a", "b"})
attribute.ByteSlice("payload", []byte("data")) // v1.44.0+
attribute.Int64Slice("ids", []int64{1, 2, 3})
attribute.Float64Slice("values", []float64{1.1, 2.2})
attribute.BoolSlice("flags", []bool{true, false})
attribute.Slice("nested", attribute.StringValue("a"), attribute.Int64Value(1)) // v1.44.0+
attribute.Map("labels", attribute.String("region", "eu")) // v1.45.0+
```

### Attribute Sets
```go
// Create reusable attribute set
attrs := attribute.NewSet(
    attribute.String("service.name", "api"),
    attribute.String("service.version", "1.0.0"),
)

// Filter attributes
filtered, excluded := attrs.Filter(func(kv attribute.KeyValue) bool {
    return kv.Key != "service.version"
})
_ = excluded // attributes removed by the filter
```

For incremental filtering or deduplication, `attribute.NewHasher()` computes the same
`Distinct` identifier as `Set.Equivalent()` without first constructing a set. Supply attributes
to `Write` in ascending key order with no duplicates (retain the last value for duplicate keys),
call `Distinct`, and use `Reset` before reusing the hasher. Its zero value is not usable.

## Propagation

### Context Propagation
```go
// Create composite propagator
propagator := propagation.NewCompositeTextMapPropagator(
    propagation.TraceContext{},  // W3C Trace Context
)

// Set global propagator
otel.SetTextMapPropagator(propagator)

// Extract from HTTP headers
ctx = propagator.Extract(ctx, propagation.HeaderCarrier(r.Header))

// Inject into HTTP headers
propagator.Inject(ctx, propagation.HeaderCarrier(w.Header()))
```

## Logs API

Since core v1.47.0, `otel/log` and `otel/sdk/log` are **stable** and share the
v1.x line with traces and metrics. The OTLP log exporters and the `logtest` helpers
remain on a separate v0.x line (see the module-versioning table in SKILL.md); `stdoutlog` is stable on v1.x since v1.48.0 ([versions.yaml@v1.48.0](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/versions.yaml)). The Logs API
primarily provides a bridge for existing logging libraries.

`go.opentelemetry.io/otel/log/global` is deprecated since v1.47.0; use `otel.Logger`,
`otel.GetLoggerProvider`, and `otel.SetLoggerProvider` instead. The contrib log bridges
(v0.21.0+, contrib v1.47.0) default to `otel.GetLoggerProvider()`.

### Core Types
```go
log.LoggerProvider     // Creates Loggers
log.Logger             // Emits log records
log.Record             // Log record with attributes
attribute.Value        // Log body value (v0.21.0+)
log.Severity           // Log severity level
```

### Creating Loggers and Emitting Records
```go
// Get logger (use import path as name)
logger := otel.Logger("github.com/user/pkg")

// Optionally skip expensive record construction. Do not cache the result: it can change.
// EnabledParameters is a plain struct; set fields directly.
params := log.EnabledParameters{Severity: log.SeverityInfo}
if logger.Enabled(ctx, params) {
    var rec log.Record
    rec.SetTimestamp(time.Now())
    rec.SetSeverity(log.SeverityInfo)
    rec.SetBody(attribute.StringValue("User logged in"))
    rec.AddAttributes(
        attribute.String("user.id", userID),
        attribute.String("session.id", sessionID),
    )
    logger.Emit(ctx, rec)
}

// Attach an error to a log record (otel/log v0.18.0+; released with core v1.42.0)
// The SDK automatically sets exception attributes (exception.type, exception.message)
var rec log.Record
rec.SetSeverity(log.SeverityError)
rec.SetBody(attribute.StringValue("operation failed"))
rec.SetErr(err) // Attaches error; SDK sets exception attributes automatically
logger.Emit(ctx, rec)

// Read back the error from a record
if recordErr := rec.Err(); recordErr != nil {
    // Handle the error
}
```

### Severity Levels
```go
log.SeverityTrace1 through log.SeverityTrace4
log.SeverityDebug1 through log.SeverityDebug4
log.SeverityInfo1 through log.SeverityInfo4
log.SeverityWarn1 through log.SeverityWarn4
log.SeverityError1 through log.SeverityError4
log.SeverityFatal1 through log.SeverityFatal4
```

### Log Values
```go
attribute.StringValue("text")
attribute.IntValue(42)
attribute.Int64Value(int64(42))
attribute.Float64Value(3.14)
attribute.BoolValue(true)
attribute.ByteSliceValue([]byte("data"))
attribute.SliceValue(attribute.StringValue("a"), attribute.StringValue("b"))
attribute.MapValue(attribute.String("key", "value"))
```

## Logging Bridges

Logging bridges connect existing logging libraries to OpenTelemetry.

> otelzap and otelslog add source (`code.*`) attributes only when configured; see
> [instrumentation-libraries.md](instrumentation-libraries.md#logging-bridges).

```go
import (
    // For zap logging
    "go.opentelemetry.io/contrib/bridges/otelzap"

    // For slog logging (Go 1.21+)
    "go.opentelemetry.io/contrib/bridges/otelslog"

    // For logrus logging
    "go.opentelemetry.io/contrib/bridges/otellogrus"

    // For logr logging
    "go.opentelemetry.io/contrib/bridges/otellogr"
)
```

### Example: zap bridge
```go
// Create zap logger with OpenTelemetry bridge
core := zapcore.NewTee(
    zapcore.NewCore(encoder, os.Stdout, zapcore.InfoLevel),
    otelzap.NewCore("my-service", otelzap.WithLoggerProvider(loggerProvider)),
)
logger := zap.New(core)
```

### Example: slog bridge
```go
// Create slog handler with OpenTelemetry bridge
handler := otelslog.NewHandler("my-service", otelslog.WithLoggerProvider(loggerProvider))
logger := slog.New(handler)
```
