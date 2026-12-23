# Java SDK Setup with Declarative Configuration

Configure the OpenTelemetry SDK in Java via declarative YAML configuration. Three setup
paths exist. The Javaagent and manual autoconfigure both read an external file via
the `otel.config.file` system property or `OTEL_CONFIG_FILE` environment variable. The Spring Boot
Starter is different: it embeds the declarative config inline under the `otel:` key in
`application.yaml`/`application.properties`, opting in via the `otel.file_format` property — it
does not read an external `otel.config.file` (see Key API Facts).

For the YAML configuration schema, load the `otel-declarative-config` skill.

## Sources of Truth

For YAML schema details, fetch the upstream sources listed in the `otel-declarative-config`
skill. For Java-specific facts:

| Fact | Fetch |
|---|---|
| Latest BOM (`opentelemetry-bom`) | `gh api repos/open-telemetry/opentelemetry-java/releases/latest -q '.tag_name'` |
| Latest Javaagent | `gh api repos/open-telemetry/opentelemetry-java-instrumentation/releases/latest -q '.tag_name'` |
| SDK declarative-config accepted and preferred `file_format` for a selected BOM tag | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-java/<selected-sdk-tag>/sdk-extensions/declarative-config/src/main/java/io/opentelemetry/sdk/autoconfigure/declarativeconfig/OpenTelemetryConfigurationFactory.java` |
| Javaagent declarative-config docs (current activation flag, supported `file_format`) | `WebFetch https://opentelemetry.io/docs/zero-code/java/agent/declarative-configuration/` |
| Javaagent declarative-config smoke fixture (parser truth for selected agent tag) | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-java-instrumentation/<selected-agent-tag>/smoke-tests/src/test/resources/declarative-config.yaml` |
| Javaagent CHANGELOG (when each schema rc landed) | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-java-instrumentation/<selected-agent-tag>/CHANGELOG.md` |
| Generated Java instrumentation config reference (names, types, defaults, deprecations) | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-java-instrumentation/<selected-agent-tag>/docs/declarative-configuration-example.yaml` |
| Spring Boot Starter declarative-config fixture (selected starter tag) | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-java-instrumentation/<selected-agent-tag>/smoke-tests-otel-starter/spring-boot-2/src/testDeclarativeConfig/resources/application.yaml` |
| Spring Boot starter docs | `WebFetch https://opentelemetry.io/docs/zero-code/java/spring-boot-starter/` |

## Javaagent Download

The Javaagent JAR has no compile dependencies for auto-instrumentation. Download the latest
release directly:

```bash
curl -L -o opentelemetry-javaagent.jar \
  https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar
```

## Activation

```bash
java -javaagent:opentelemetry-javaagent.jar \
     -Dotel.config.file=configs/otel.yaml \
     -jar myservice.jar
```

Declarative config works in Javaagent 2.9.0+ (agent docs still call it experimental) via
`otel.config.file`; the `otel.experimental.config.file` alias is gone since Javaagent 2.29.0 (SDK
1.63.0). Newer agents track newer schemas, so check the accepted range and use the `file_format`
the embedded SDK's tag-matched parser prefers (avoids compatibility warnings); release fixtures can lag it.
SDK BOM 1.69.1 and Javaagent/Spring Boot Starter 2.34.0 (embedding SDK 1.68.0) accept `0.4`/`1.*`
and prefer `"1.2"` ([SDK v1.69.1 parser](https://github.com/open-telemetry/opentelemetry-java/blob/v1.69.1/sdk-extensions/declarative-config/src/main/java/io/opentelemetry/sdk/autoconfigure/declarativeconfig/OpenTelemetryConfigurationFactory.java);
evidence and the per-runtime table:
[`otel-declarative-config` runtime compatibility](../../otel-declarative-config/references/runtime-compatibility.md)).
Other notes in this file apply to 2.34.0. Keep the embedded SDK distinct from the
independently released BOM, and infer neither from `main` or the support matrix.

When `otel.config.file` / `OTEL_CONFIG_FILE` is set, all other SDK autoconfigure properties are
ignored except agent-only properties (see Key API Facts).

Without the Javaagent, the same forms work for SDK autoconfigure only with the `-alpha` artifact
`io.opentelemetry:opentelemetry-sdk-extension-declarative-config` (managed by
`opentelemetry-bom-alpha`, not `opentelemetry-bom`) on the classpath; otherwise setting the file
throws `ConfigurationException` (SDK 1.69.1
[`AutoConfiguredOpenTelemetrySdkBuilder`](https://github.com/open-telemetry/opentelemetry-java/blob/v1.69.1/sdk-extensions/autoconfigure/src/main/java/io/opentelemetry/sdk/autoconfigure/AutoConfiguredOpenTelemetrySdkBuilder.java);
[record](../../otel-declarative-config/references/runtime-compatibility.md)).

## YAML Config

For the canonical structure, fetch `examples/otel-sdk-config.yaml` (see the
`otel-declarative-config` skill's Sources of Truth). For the correct `file_format` string,
use the selected Javaagent parser/docs/fixtures. The generic language support matrix is
coverage metadata and may not be the exact YAML literal accepted by the Javaagent.

```yaml
# file_format: use the preferred literal for the selected Javaagent version
resource:
  attributes:
    - name: service.name
      value: "${SERVICE_NAME:-myservice}"
    - name: deployment.environment.name
      value: "${DEPLOY_ENV:-development}"

# Tracer/meter/logger provider blocks: structure per the canonical example.
# Java-specific quirk: all duration values must be in milliseconds (e.g., 5000, not "5s").
```

## Adding Manual Instrumentation

The Javaagent registers `GlobalOpenTelemetry` automatically. Use it to get tracers/meters:

```java
import io.opentelemetry.api.GlobalOpenTelemetry;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.api.metrics.Meter;

Tracer tracer = GlobalOpenTelemetry.getTracer("mycompany.com/myservice");
Meter meter = GlobalOpenTelemetry.getMeter("mycompany.com/myservice");
```

For autoconfigure setups (no Javaagent):

```java
import io.opentelemetry.sdk.autoconfigure.AutoConfiguredOpenTelemetrySdk;

// Reads -Dotel.config.file or OTEL_CONFIG_FILE, falls back to env vars
AutoConfiguredOpenTelemetrySdk sdk =
    AutoConfiguredOpenTelemetrySdk.builder().setResultAsGlobal().build();
```

## Key API Facts

- **Spring Boot Starter activation**: unlike the Javaagent/autoconfigure, the starter does
  not load an external file. Embed the declarative config inline under the `otel:` key in
  `application.yaml` (or as `otel.*` properties in `application.properties`) and opt in by
  setting `otel.file_format` (for example, `file_format: "1.2"`; verify the
  selected release's parser and fixture). The presence of `otel.file_format` is what switches the starter into
  declarative-config mode.
- **Shutdown hook**: The Javaagent and autoconfigure both register a JVM shutdown hook automatically — no manual `sdk.close()` needed.
- **Zipkin exporter removal**: SDK/BOM 1.65.0 stops publishing the deprecated
  `opentelemetry-exporter-zipkin`; migrate direct Zipkin export to
  OTLP or send OTLP to a Collector with a Zipkin-compatible exporter before upgrading. The
  Javaagent still accepts `otel.traces.exporter=zipkin` and `otel.exporter.zipkin.endpoint`, but both
  are deprecated in favor of OTLP configuration and rejected when the v3 preview is enabled.
- **Declarative-config model builders**: SDK/BOM 1.66.0 renamed the generated declarative-config
  model POJO setters from `with<Prop>` to `set<Prop>` (breaking). Code that builds the config model
  programmatically must be updated; YAML files are unaffected. SDK/BOM 1.69.0 changed
  `DeclarativeConfigResult.getSdk()` to return `OpenTelemetrySdk` instead of
  `ExtendedOpenTelemetrySdk` (breaking;
  [v1.69.0 CHANGELOG](https://github.com/open-telemetry/opentelemetry-java/blob/v1.69.0/CHANGELOG.md), #9038).
- **Agent-only properties**: startup options read before the file cannot be set via declarative
  config: `otel.javaagent.` + `extensions`, `enabled`, `debug`, `logging`,
  `logging.application.logs-buffer-max-records`, `experimental.field-injection.enabled`,
  `experimental.security-manager-support.enabled`, and `configuration-file`. Set them as
  system properties or their corresponding environment variables instead.
- **Semantic-convention selection**: In declarative config, prefer
  `instrumentation/development.general.stability_opt_in_list`, a comma-separated string such as
  `database,code,messaging` or `<group>/dup` for dual emission. The older
  `general.semconv_stability.opt_in` field is deprecated. A per-domain
  `general.<code|db|messaging|rpc>.semconv.version` overrides the list: `0` old, `1` new
  (messaging/rpc also need `experimental: true`); with `1`, `dual_emit: true` emits both. Check
  the tag-matched generated config and instrumentation metadata because support differs by domain
  and instrumentation.
- **Starter thread details**: The Starter can add experimental `thread.id` and `thread.name`
  to spans with `distribution.spring_starter.thread_details_enabled: true`. This path is
  Starter-only; the Javaagent uses the separate
  `distribution.javaagent.thread_details_enabled` path.

Values hold for the named releases; check the current release before relying on them.
