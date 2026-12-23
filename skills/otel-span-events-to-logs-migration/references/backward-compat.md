# Backward Compatibility: The SDK Bridge

When downstream systems (backends, dashboards, alerting rules) depend on span events appearing in the same proto envelope as the span, the SDK bridge preserves this behavior after migration.

## What It Is

An SDK-based log processor that:
1. Intercepts log records that represent events (identified by a non-empty `event_name` LogRecord field)
2. Converts them to span events on the current span, when the record's `TraceId`/`SpanId` match the current recording span
3. Copies the record's timestamp and attributes onto the span event

This means the log-based event appears as a traditional span event in the exported span data, while also being available as a log record if a log exporter is configured. Bridging does not remove the record from the normal log pipeline.

Specification v1.64.0 specifies the bridge as the "Event to span event bridge" [LogRecordProcessor](https://github.com/open-telemetry/opentelemetry-specification/blob/v1.64.0/specification/logs/sdk.md#event-to-span-event-bridge) (Status: Development), which defines these exact bridging conditions.

## When to Use It

Use the bridge when:
- a backend requires span events in the span proto (e.g., for timeline visualization)
- alerting rules query span events directly
- dashboards depend on span event fields
- migrating incrementally and some consumers have not adapted yet

Do NOT use the bridge when:
- the backend already supports log-based events correlated to traces
- you are starting fresh with no legacy consumers
- you want a clean break from span events

## How to Configure It

### Via Declarative Configuration

When available for the language SDK, add the bridge processor to the log pipeline in the declarative config. The processor key is defined in the [opentelemetry-configuration v1.2.0 schema](https://github.com/open-telemetry/opentelemetry-configuration/blob/v1.2.0/schema/logger_provider.yaml) as `event_to_span_event_bridge/development` (the `/development` suffix marks it experimental):

```yaml
# OpenTelemetry SDK declarative configuration
logger_provider:
  processors:
    - event_to_span_event_bridge/development: {}
    - batch:
        exporter:
          otlp_http:
            endpoint: "http://collector:4318"
```

A schema key does not imply SDK support. Java 1.69.1 declarative config maps this key to its incubator bridge. Python 1.46.2 (`opentelemetry-configuration` 0.67b2) parses the key, but `configure_sdk` raises `ConfigurationError` because only `batch` and `simple` log record processors are supported. The JavaScript Node SDK (experimental 0.220.0 through 0.303.0) parses the key but fails to construct the processor (`unknown LogRecordProcessor name`, worded `unknown LogRecordProcessor name in configuration` since 0.302.0; from 0.302.0 this happens unless a ComponentProvider passed through `startNodeSdk()`'s `componentProviderRegistries` option supplies it), so `startNodeSdk()` / `startNodeSDK()` logs the error and returns a no-op SDK; 0.213.0 through 0.219.0 build only `batch` and `simple` log processors and skip the key without error, so the SDK starts without the bridge. `new NodeSDK()` is unaffected. Check the target SDK's processor-construction path, not just its parser, before relying on it.

Evidence at the release tags: Java [`LogRecordProcessorFactory`](https://github.com/open-telemetry/opentelemetry-java/blob/v1.69.1/sdk-extensions/declarative-config/src/main/java/io/opentelemetry/sdk/autoconfigure/declarativeconfig/LogRecordProcessorFactory.java#L47-L48) at v1.69.1; Python [`_logger_provider.py`](https://github.com/open-telemetry/opentelemetry-python/blob/v1.46.2/opentelemetry-configuration/src/opentelemetry/configuration/_logger_provider.py#L285-L295) at v1.46.2; JavaScript [`create-from-config.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.303.0/experimental/packages/opentelemetry-sdk-node/src/create-from-config.ts#L707-L719) and `start.ts` at experimental/v0.303.0, the reworded error first at [`create-from-config.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.302.0/experimental/packages/opentelemetry-sdk-node/src/create-from-config.ts#L687-L699) at experimental/v0.302.0, `utils.ts` at experimental/v0.219.0 and v0.220.0.

### Via Code

The bridge is a log record processor. Add a bridge implementation provided by
the target language SDK to the LoggerProvider alongside any export processors.
Do not infer support from the specification alone: the specification says SDKs
SHOULD provide the processor, and implementation availability varies by language.

For example, OpenTelemetry Java 1.69.1 provides the bridge in the incubator SDK
extension:

```java
// Java example -- opentelemetry-sdk-extension-incubator
SdkLoggerProvider loggerProvider = SdkLoggerProvider.builder()
    .addLogRecordProcessor(EventToSpanEventBridge.create())
    .addLogRecordProcessor(BatchLogRecordProcessor.builder(otlpExporter).build())
    .build();
```

The specification does not require a particular ordering between the bridge and
other processors. Follow the target SDK's processor-composition semantics. If
you only want span events and do not want separate log export, configure only
the bridge where the SDK permits that pipeline.

## Migration Path

1. Start with the bridge enabled
2. Update downstream consumers to read from logs instead of span events
3. Once all consumers are migrated, remove the bridge
4. The bridge is a transitional tool, not a permanent fixture

## Reference Implementations

- Specification: [Event to span event bridge](https://github.com/open-telemetry/opentelemetry-specification/blob/v1.64.0/specification/logs/sdk.md#event-to-span-event-bridge)
- Java: `io.opentelemetry.sdk.extension.incubator.logs.EventToSpanEventBridge` in `opentelemetry-sdk-extension-incubator`
- Java bridge source: [`EventToSpanEventBridge`](https://github.com/open-telemetry/opentelemetry-java/blob/v1.69.1/sdk-extensions/incubator/src/main/java/io/opentelemetry/sdk/extension/incubator/logs/EventToSpanEventBridge.java). The contrib predecessor, removed in opentelemetry-java-contrib v1.60.0, was `io.opentelemetry.contrib:opentelemetry-processors`'s `io.opentelemetry.contrib.eventbridge.EventToSpanEventBridge`; its [v1.57.0 release documentation](https://github.com/open-telemetry/opentelemetry-java-contrib/tree/v1.57.0/processors#event-to-spanevent-bridge) directs users to this SDK incubator implementation.
