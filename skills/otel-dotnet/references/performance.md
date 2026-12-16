# OpenTelemetry .NET Performance Tuning

Performance tuning reference for OpenTelemetry .NET SDK. Covers sampling, batch processing, metric readers, Views for cardinality control, exporter configuration, async context, and graceful shutdown.

---

## Performance Impact by Signal

| Signal | Unsampled Overhead | Sampled Overhead | Primary Cost |
|--------|--------------------|------------------|--------------|
| Traces | Low (null or propagation-only Activity) | Moderate | Allocations, export I/O |
| Metrics | N/A (always collected) | N/A | Aggregation, cardinality |
| Logs | Low (check enabled before building record) | Low-moderate | Serialization, export I/O |

---

## Default Configuration Values

Exact numeric defaults can shift between releases. For authoritative values, check the CHANGELOG or source constants:

- `BatchExportProcessor<T>` defaults: `src/OpenTelemetry/BatchExportProcessor.cs`
- `PeriodicExportingMetricReader` defaults: `src/OpenTelemetry/Metrics/Reader/PeriodicExportingMetricReader.cs`
- `OtlpExporterOptions` defaults: `src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptions.cs`

| Parameter | Environment Variable |
|-----------|---------------------|
| Batch span queue size | `OTEL_BSP_MAX_QUEUE_SIZE` |
| Batch span export size | `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` |
| Batch scheduled delay | `OTEL_BSP_SCHEDULE_DELAY` |
| Batch exporter timeout | `OTEL_BSP_EXPORT_TIMEOUT` |
| Batch log queue size | `OTEL_BLRP_MAX_QUEUE_SIZE` |
| Batch log export size | `OTEL_BLRP_MAX_EXPORT_BATCH_SIZE` |
| Batch log scheduled delay | `OTEL_BLRP_SCHEDULE_DELAY` |
| Batch log exporter timeout | `OTEL_BLRP_EXPORT_TIMEOUT` |
| Metric export interval | `OTEL_METRIC_EXPORT_INTERVAL` |
| Metric export timeout | `OTEL_METRIC_EXPORT_TIMEOUT` |
| Metric export batch size (core 1.21.0+) | `OTEL_METRIC_EXPORT_MAX_BATCH_SIZE` |
| OTLP export timeout | `OTEL_EXPORTER_OTLP_TIMEOUT` |
| OTLP compression | `OTEL_EXPORTER_OTLP_COMPRESSION` |
| OTLP metrics default histogram aggregation | `OTEL_EXPORTER_OTLP_METRICS_DEFAULT_HISTOGRAM_AGGREGATION` |

---

## Sampling

Sampling is the single most impactful performance lever for traces. Unsampled
activities are not recorded or exported, but the SDK may still create a
propagation-only `Activity` for a root or remote-parent span so that trace context
continues downstream. A dropped local child may instead make `StartActivity` return
`null`.

### Head Sampling

Configure a sampler at `TracerProviderBuilder` level:

```csharp
using var tracerProvider = Sdk.CreateTracerProviderBuilder()
    // Sample 10% of new traces; respect parent sampling decision for in-flight traces
    .SetSampler(new ParentBasedSampler(new TraceIdRatioBasedSampler(0.1)))
    .AddOtlpExporter()
    .Build();
```

`TraceIdRatioBasedSampler` makes sampling decisions based on the trace ID, ensuring consistent sampling across a distributed trace when applied without a `ParentBasedSampler` wrapper. `ParentBasedSampler` defers to the upstream decision when a parent context is present and applies the root sampler otherwise.

### Via Environment Variable

```bash
# "traceidratio" with ratio, "always_on", "always_off", "parentbased_traceidratio", etc.
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

See the [OpenTelemetry spec sampler names](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/#general-sdk-configuration) for valid values.

### Sampling Decision Impact

```text
AlwaysOnSampler             -> Full Activity lifecycle: allocation + recording + export
ParentBasedSampler(new TraceIdRatioBasedSampler(0.1)) -> about 90% non-recording, 10% fully recorded
TraceIdRatioBasedSampler(0.1) -> Consistent 10% sampling ignoring parent
AlwaysOffSampler            -> No recording/export; context may still use propagation-only Activities
```

Core 1.19.0 added `AlwaysRecordSampler(rootSampler)`, which turns the wrapped sampler's
`Drop` decisions into `RecordOnly`: every span is created and passed to processors, but
only sampled spans are exported. This removes the sampling saving on in-process cost, so
use it only when a processor must see all spans.

Core 1.17.0 also emits a verbose `OpenTelemetry-Sdk` self-diagnostics event when
`ParentBasedSampler` drops an activity because its local parent is not recorded.

> **Tail sampling**: For decisions based on complete traces (error rate, latency thresholds), use the OpenTelemetry Collector's tail sampling processor. Combine SDK head sampling with Collector tail sampling for a common production pattern.

---

## Batch Processor Tuning

`BatchActivityExportProcessor` buffers completed `Activity` objects in a queue and exports them asynchronously in batches. It wraps `BatchExportProcessor<Activity>`.

### How It Works

```text
Application thread                 BatchActivityExportProcessor thread
      |                                          |
  activity.Stop() --enqueue-->  queue (MaxQueueSize)
      |                                          |
      |                            timer fires (ScheduledDelayMilliseconds)
      |                            OR batch full (MaxExportBatchSize)
      |                                          |
      |                             --export batch--> Exporter
```

### Configuration via OtlpExporterOptions

When using `AddOtlpExporter()`, the batch options are accessible through `OtlpExporterOptions.BatchExportProcessorOptions`:

```csharp
using var tracerProvider = Sdk.CreateTracerProviderBuilder()
    .AddSource("MyApp")
    .AddOtlpExporter(options =>
    {
        options.ExportProcessorType = ExportProcessorType.Batch;
        options.BatchExportProcessorOptions.MaxQueueSize = 4096;
        options.BatchExportProcessorOptions.MaxExportBatchSize = 1024;
        options.BatchExportProcessorOptions.ScheduledDelayMilliseconds = 10000;
    })
    .Build();
```

Check `BatchExportActivityProcessorOptions` in source for current defaults; they are also configurable via the `OTEL_BSP_*` environment variables.

### Tuning for Throughput

For high-volume services (many spans per second), increase queue and batch sizes to absorb bursts and reduce the number of export calls per unit time.

### Tuning for Latency

For services where trace delivery speed matters (live debugging, alerting), decrease `ScheduledDelayMilliseconds` and `MaxExportBatchSize` to export smaller batches more frequently.

### Queue Full Behavior

When the queue fills, new spans are dropped instead of blocking the application.
The processor tracks the drop count and emits an `OpenTelemetry-Sdk` `EventSource`
summary when it shuts down.

### SimpleActivityExportProcessor

`SimpleActivityExportProcessor` exports activities synchronously on `activity.Stop()`. It adds latency to every activity ending. Use it for:
- Tests and local development (deterministic behavior)
- Short-lived CLI tools that must flush before exit

```csharp
// Direct use (low-level)
var processor = new SimpleActivityExportProcessor(exporter);
```

`AddOtlpExporter()` with `ExportProcessorType = ExportProcessorType.Simple` does not use this processor: in OTLP exporter 1.22.0 (breaking) it exports each item in order on a processor thread, queues at most 2048, and may not have exported when `Stop()` returns. Call `ForceFlush()` and check its result to wait ([CHANGELOG@core-1.22.0](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.22.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/CHANGELOG.md)).

---

## Metric Reader Tuning

### PeriodicExportingMetricReader

`PeriodicExportingMetricReader` drives metric collection and export on a configurable interval. The metrics console exporter, for instance, flushes on this cycle.

```csharp
using var meterProvider = Sdk.CreateMeterProviderBuilder()
    .AddMeter("MyApp")
    .AddReader(new PeriodicExportingMetricReader(
        exporter: new OtlpMetricExporter(new OtlpExporterOptions()),
        exportIntervalMilliseconds: 30000,  // More frequent than the default
        exportTimeoutMilliseconds: 15000))
    .Build();
```

Check `PeriodicExportingMetricReader.cs` for the current defaults (`DefaultExportIntervalMilliseconds`, `DefaultExportTimeoutMilliseconds`).

By default a collection is exported in one request. `MaxExportBatchSize` (core 1.21.0+; also the
`maxExportBatchSize` constructor parameter and the env var above) splits a collection into
serially exported batches of at most that many points; the export timeout applies per batch:

```csharp
.AddOtlpExporter((exporterOptions, readerOptions) =>
{
    readerOptions.PeriodicExportingMetricReaderOptions.MaxExportBatchSize = 1_000;
})
```

Interval tradeoffs:
- Default: standard for dashboards and alerting
- Shorter intervals: near-real-time visibility, higher export overhead
- Longer intervals: reduced overhead, coarser freshness

---

## Views for Cardinality Control

Views filter or transform metric streams before aggregation, reducing the number of unique time series stored and exported. They are the primary lever for cardinality control in .NET.

### Drop High-Cardinality Attributes

Use `TagKeys` on `MetricStreamConfiguration` to allowlist the attributes to retain. Attributes not in the list are dropped before aggregation:

```csharp
using var meterProvider = Sdk.CreateMeterProviderBuilder()
    .AddMeter("MyApp")
    .AddView(
        instrumentName: "http.server.request.duration",
        metricStreamConfiguration: new MetricStreamConfiguration
        {
            // Keep only these attributes; drop everything else (e.g. user.id)
            TagKeys = new[] { "http.request.method", "http.response.status_code", "url.scheme" },
        })
    .AddOtlpExporter()
    .Build();
```

### Exclude Specific Attributes

Core 1.17.0 added `ExcludedTagKeys` for the inverse case: preserve all attributes
except a small denylist.

```csharp
.AddView(
    instrumentName: "http.server.request.duration",
    metricStreamConfiguration: new MetricStreamConfiguration
    {
        ExcludedTagKeys = new[] { "user.id", "request.id" },
    })
```

`TagKeys` and `ExcludedTagKeys` are mutually exclusive. Setting both causes the
view to be ignored.

### Drop a Metric Entirely

```csharp
.AddView(
    instrumentName: "process.runtime.dotnet.gc.collections.count",
    metricStreamConfiguration: MetricStreamConfiguration.Drop)
```

The `process.runtime.*` names apply to targets before .NET 9; on .NET 9 and later the
runtime instrumentation forwards the built-in `System.Runtime` meter (`dotnet.gc.collections`, …).

### Wildcard / Predicate-Based Views

```csharp
.AddView(viewConfig: instrument =>
{
    // Drop all metrics whose name starts with "process.runtime."
    if (instrument.Name.StartsWith("process.runtime.", StringComparison.OrdinalIgnoreCase))
    {
        return MetricStreamConfiguration.Drop;
    }
    return null; // null = use default configuration
})
```

### Per-Instrument Cardinality Limit

```csharp
.AddView(
    instrumentName: "http.server.request.duration",
    metricStreamConfiguration: new MetricStreamConfiguration
    {
        CardinalityLimit = 500,  // Max unique tag combinations for this metric
    })
```

Metric attribute cardinality is the product of unique values across all recorded attributes. Attributes like user IDs or request IDs are unbounded. Attributes like HTTP method or status code are bounded. Always apply `TagKeys` allowlists to instruments that record unbounded attributes.

---

## Exporter Configuration

### Protocol Choice

| Aspect | gRPC (`OtlpExportProtocol.Grpc`) | HTTP/Protobuf (`OtlpExportProtocol.HttpProtobuf`) |
|--------|----------------------------------|---------------------------------------------------|
| Default port | 4317 | 4318 |
| .NET target | .NET and .NET Standard 2.1 (deprecated for .NET Framework / .NET Standard 2.0) | All targets |
| Connection | Single long-lived connection | HTTP/1.1 or HTTP/2 |
| Best for | Persistent connections, high throughput | Firewalls, load balancers, .NET Framework |

> **Note**: `OtlpExportProtocol.Grpc` is marked `[Obsolete]` for .NET Framework / .NET Standard 2.0 targets. For cross-target libraries, prefer `HttpProtobuf`. The default protocol on .NET and .NET Standard 2.1 is `Grpc`; on .NET Framework / .NET Standard 2.0 it is `HttpProtobuf`. See `OtlpExporterOptions.cs` source for the compile-time conditional (`NETFRAMEWORK || NETSTANDARD2_0`).

```csharp
.AddOtlpExporter(options =>
{
    options.Protocol = OtlpExportProtocol.HttpProtobuf;
    options.Endpoint = new Uri("http://collector:4318");
})
```

### Timeout

The OTLP exporter's `TimeoutMilliseconds` property controls how long an individual export attempt waits before being cancelled. Route the default value to `OtlpExporterOptions.cs` source rather than asserting it here; it is controlled by `OTEL_EXPORTER_OTLP_TIMEOUT` (milliseconds).

Since core 1.21.0, an export is cancelled at the shorter of `TimeoutMilliseconds` and the
caller's timeout (batch processor, metric reader, or `MeterProvider.ForceFlush`); serialization
counts toward it.

```csharp
.AddOtlpExporter(options =>
{
    options.TimeoutMilliseconds = 5000; // Override the default
})
```

### Request and Response Size Limits

Core 1.18.0 added `MaxRequestSizeBytes` and `MaxResponseSizeBytes` to
`OtlpExporterOptions`. The request limit defaults to 64 MiB (reduced from 128 MiB in a
breaking behavior change), and the response limit defaults to 4 MiB. An oversized request
batch is dropped in its entirety; an oversized response is discarded and treated as a
non-retryable failure.

```csharp
.AddOtlpExporter(options =>
{
    options.MaxRequestSizeBytes = 128 * 1024 * 1024;
    options.MaxResponseSizeBytes = 8 * 1024 * 1024;
})
```

The maximum supported request limit is 256 MiB. Size is measured before compression, and
the receiver may enforce its own request-size limit.

### Redirects

Since core 1.20.1 (breaking), `HttpClient` instances the OTLP exporter creates itself do not
follow HTTP redirects; a `3xx` response is a failed export. Point the exporter at the final
endpoint. An `HttpClient` from the `HttpClientFactory` option or `IHttpClientFactory` uses its
own redirect policy (follows redirects by default); see the exporter README's "Configure
HttpClient" section at the core tag.

### Compression

The OTLP exporter supports `none` and `gzip` compression. Configure it with
`OtlpExporterOptions.Compression` or `OTEL_EXPORTER_OTLP_COMPRESSION=gzip`; when using
`UseOtlpExporter`, signal-specific compression env vars such as
`OTEL_EXPORTER_OTLP_TRACES_COMPRESSION` are also supported.

### Retry

The OTLP exporter supports opt-in retry behavior via the experimental feature flag `OTEL_DOTNET_EXPERIMENTAL_OTLP_RETRY`. Valid values:
- `in_memory`: retry failed exports in memory
- `disk`: persist failed payloads to disk and retry later (requires `OTEL_DOTNET_EXPERIMENTAL_OTLP_DISK_RETRY_DIRECTORY_PATH`)

Since core 1.20.1, disk retry storage is partitioned per exporter `Protocol`/`Endpoint`/`Headers`,
so payloads stored on disk by earlier versions are not resent after upgrading.

Since core 1.21.0 (breaking), on non-Windows .NET, creating the exporter with disk retry throws
`UnauthorizedAccessException` when another user could modify the retry directory or a parent.
In OTLP exporter 1.22.0 (breaking), group- or other-writable directories are rejected even with the
sticky bit (such as `/tmp`), as are paths whose owner cannot be determined ([CHANGELOG@core-1.22.0](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.22.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/CHANGELOG.md)).
`OTEL_DOTNET_EXPERIMENTAL_OTLP_DISK_RETRY_CHECK_PERMISSIONS=false` disables the check; see the
exporter README's "Experimental features" for the exact rule and trade-off.

Retry is not enabled by default. For production resilience, consider placing an OpenTelemetry Collector on localhost and delegating retry/buffering to it.

### Exporter Processor Type

The OTLP exporter defaults to `ExportProcessorType.Batch`. Switch to `Simple` only for development or CLI tools; in 1.22.0 it does not export on the ending thread, so call `ForceFlush()` before exit:

```csharp
.AddOtlpExporter(options =>
{
    options.ExportProcessorType = ExportProcessorType.Simple; // Development only
})
```

---

## Async Context and Activity Propagation

### Automatic Flow via AsyncLocal

`Activity.Current` is backed by `AsyncLocal<Activity>`, part of the .NET runtime's `ActivitySource` implementation. This means the current span flows automatically across `await` points within a single logical async chain:

```csharp
// Requires an ActivityListener, or an OTel provider registered with AddSource("MyApp").
// Activity.Current flows automatically into all awaited calls when the activity is created.
using var activity = activitySource.StartActivity("outer");
await DoSomethingAsync(); // Activity.Current == activity inside here
await DoSomethingElseAsync(); // Still activity
```

No manual propagation is needed for standard `async`/`await` code.

### Non-Awaited Boundaries Require Manual Propagation

`Activity.Current` normally flows into `Task.Run` through `ExecutionContext`, but it may not flow when context propagation is suppressed, when work is scheduled independently, or when callbacks run after the originating scope has exited:

```csharp
using var activity = activitySource.StartActivity("producer");
var parentContext = activity?.Context ?? default; // Capture before forking

// Fire-and-forget: capture the parent explicitly so the work item is deterministic.
_ = Task.Run(async () =>
{
    // Restore or propagate the captured parent context explicitly.
    using var childActivity = activitySource.StartActivity(
        "consumer",
        ActivityKind.Consumer,
        parentContext);
    await ProcessAsync();
});
```

For background workers, message consumers, and queued work items, extract the propagation context at the producer boundary and inject it into the work item payload (e.g., as W3C Trace Context headers), then restore it at the consumer boundary.

### Context Propagation Across Service Boundaries

Always extract context at ingress and inject at egress:

```csharp
// At ingress (e.g., ASP.NET Core middleware handles this automatically)
var propagator = Propagators.DefaultTextMapPropagator;
var context = propagator.Extract(default, request.Headers, (headers, name) =>
    headers.TryGetValue(name, out var value) ? new[] { value.ToString() } : []);

// At egress
propagator.Inject(new PropagationContext(Activity.Current?.Context ?? default, Baggage.Current),
    request.Headers, (headers, name, value) => headers[name] = value);
```

---

## Graceful Shutdown

Proper shutdown ensures buffered telemetry is flushed before the process exits.

### With .NET Generic Host (Recommended)

When using `services.AddOpenTelemetry()`, the SDK registers a hosted service (`TelemetryHostedService`) that initializes providers on startup. Providers are registered as singletons and disposed by the DI container on host shutdown — no manual shutdown code is required:

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(b => b.AddSource("MyApp").AddOtlpExporter())
    .WithMetrics(b => b.AddMeter("MyApp").AddOtlpExporter());

// On host.StopAsync() or Ctrl+C, providers are disposed automatically
var app = builder.Build();
await app.RunAsync();
```

### Without Generic Host

For SDK 1.10.0 and newer, prefer `OpenTelemetrySdk.Create(...)` when a non-hosted process
needs one lifecycle boundary for multiple signals:

```csharp
using var sdk = OpenTelemetrySdk.Create(builder => builder
    .WithTracing(b => b.AddSource("MyApp").AddOtlpExporter())
    .WithMetrics(b => b.AddMeter("MyApp").AddOtlpExporter()));

// Dispose flushes and shuts down all configured providers.
```

For separate provider lifetimes, dispose each provider explicitly. `ForceFlush` is an
optional pre-exit checkpoint to drain buffered telemetry before disposal; it is not a
shutdown substitute.

```csharp
using var tracerProvider = Sdk.CreateTracerProviderBuilder()
    .AddSource("MyApp")
    .AddOtlpExporter()
    .Build();

using var meterProvider = Sdk.CreateMeterProviderBuilder()
    .AddMeter("MyApp")
    .AddOtlpExporter()
    .Build();

// ... application runs ...

// On exit: Dispose flushes buffered data and shuts down exporters.
// The `using` declarations above handle this automatically at scope end.
```

### ForceFlush

`ForceFlush` synchronously flushes all buffered telemetry without shutting down the provider. Use it when you need to guarantee delivery before a checkpoint (e.g., before a blue/green swap, before a long sleep):

```csharp
// Traces
bool flushed = tracerProvider.ForceFlush(timeoutMilliseconds: 5000);

// Metrics
bool flushed = meterProvider.ForceFlush(timeoutMilliseconds: 5000);
```

`ForceFlush` returns `true` if all data was flushed within the timeout, `false` if the timeout was exceeded or a processor failed. Both `TracerProvider` and `MeterProvider` expose `ForceFlush` as extension methods in `OpenTelemetry`.

> **Hot path warning**: Calling `ForceFlush` on the request hot path synchronously exports all buffered data, adding latency to that request. Reserve it for shutdown paths or administrative endpoints.

---

## Pipeline Reliability

The OpenTelemetry .NET SDK is designed so that telemetry failures do not crash or block the application:

- **Dropped activities avoid recording/export work** — `StartActivity` may return
  `null` or a propagation-only `Activity`, depending on the parent context
- **Metric recording never throws** — measurements are silently dropped on failure
- **Export failures are logged internally** — via `EventSource`; check ETW/dotnet-trace for diagnostics.
  Core 1.20.0+ also offers `SelfDiagnosticsOptions` file and console sinks (off by default;
  bound from the `OpenTelemetry:SelfDiagnostics` configuration section since 1.21.0). Since
  1.21.0 (breaking), `OTEL_DIAGNOSTICS.json` writes rolling `otel-dotnet-*.log` files through
  the same pipeline instead of a circular `{executable}.{pid}.log`
- **Queue overflow drops spans** — the application is not blocked

Export retries are opt-in (see the Retry section above). For reliable delivery in production, route telemetry through a local OpenTelemetry Collector that handles buffering and retry on your behalf.

---

## Sources of Truth

Inspect these paths at the exact `core-*` release tag being audited, not at `main` (paths hold
for `core-1.21.0`):

- Core changes (1.21.0 metric batching, self-diagnostics): `src/OpenTelemetry/CHANGELOG.md`
- OTLP exporter changes (1.21.0 export timeout, disk-retry permissions): `src/OpenTelemetry.Exporter.OpenTelemetryProtocol/CHANGELOG.md`
- Batch processor defaults: `src/OpenTelemetry/BatchExportProcessor.cs` and `src/OpenTelemetry/Trace/Processor/BatchExportActivityProcessorOptions.cs`
- Metric reader defaults and batching: `src/OpenTelemetry/Metrics/Reader/PeriodicExportingMetricReader.cs`
- OTLP exporter options, protocol defaults, and gRPC target split: `src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptions.cs`
- OTLP retry (experimental): `src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Implementation/ExperimentalOptions.cs`
- Hosting lifecycle: `src/OpenTelemetry.Extensions.Hosting/Implementation/TelemetryHostedService.cs`
- Environment variable names: `OTEL_BSP_*`, `OTEL_METRIC_EXPORT_*`, `OTEL_EXPORTER_OTLP_*`
