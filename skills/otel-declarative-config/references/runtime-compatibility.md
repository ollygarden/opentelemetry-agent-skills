# Runtime compatibility

Evidence and parser validation behind the SKILL.md parsers table.

## Parsers

| Runtime | Full package | Schema | Validation |
|---|---|---|---|
| Go | `go.opentelemetry.io/contrib/otelconf` | v1.0.0-rc.3 | presence only |
| Java SDK | `opentelemetry-sdk-extension-declarative-config` (`-alpha` artifact, version from `opentelemetry-bom-alpha`) | v1.2.0 | `0.4`/`1.x` accepted; anything but `"1.2"` warns |
| Java agent / Spring Boot starter | `opentelemetry-javaagent`, `opentelemetry-spring-boot-starter` | v1.2.0 | `0.4`/`1.x` accepted; anything but `"1.2"` warns |
| JavaScript | `@opentelemetry/sdk-config` (`@opentelemetry/configuration` before 0.302.0) | v1.2.0 | major must be 1; newer minor warns |
| Python | `opentelemetry-configuration` (SDK 1.46.2) | v1.2.0 | major must be 1; newer minor warns |
| Ruby | `opentelemetry-config` | v1.0.0-rc.3 | none (`file_format` not checked) |
| .NET SDK | none released ([#7658](https://github.com/open-telemetry/opentelemetry-dotnet/issues/7658)) | - | - |
| .NET auto-instrumentation | `opentelemetry-dotnet-instrumentation`, needs `OTEL_EXPERIMENTAL_FILE_BASED_CONFIGURATION_ENABLED=true` | hand-written model, no pin | none |

Evidence, at each release tag or in the published artifact:

- Go: `Makefile` `genjsonschema` downloads the `v1.0.0-rc.3` schema, the pin since contrib
  1.41.0 (CHANGELOG #8505) and still at otelconf v0.28.0 (contrib 1.48.0). The fixture
  `testdata/v1.0.0.yaml` says `"1.0-rc.2"`.
- Java SDK: `build.gradle.kts` `configurationTag = "1.2.0"`;
  `OpenTelemetryConfigurationFactory` `EXPECTED_FILE_FORMAT = "1.2"`. With a config file set but
  that artifact missing, the 1.69.1 autoconfigure jar throws `ConfigurationException`:
  `Cannot autoconfigure from config file without opentelemetry-sdk-extension-declarative-config on the classpath`.
  From 1.69.0, `DeclarativeConfigProperties` (`io.opentelemetry.api.config`) and the
  `ComponentProvider` SPI (`io.opentelemetry.sdk.autoconfigure.spi.declarativeconfig`) are stable,
  while the declarative-config artifact stays `-alpha` (CHANGELOG #8981).
- Java agent: `dependencyManagement/build.gradle.kts` `otelSdkVersion = "1.68.0"`, so the embedded
  SDK parser above applies; the published 2.34.0 agent loads `"1.2"` silently, warns on `1.1`, and
  rejects `2.0`. The agent `smoke-tests` fixture uses `1.1`, while the
  `smoke-tests-otel-starter` fixtures use `"1.2"`.
- JavaScript: `scripts/generate-config.js` `CONFIG_VERSION = 'v1.2.0'` from 0.302.0, when the
  package was renamed to `@opentelemetry/sdk-config`. The 2.x-compatible 0.223.x line (0.223.3)
  keeps `@opentelemetry/configuration`, `CONFIG_VERSION = 'v1.1.0'`, and `"1.1"`.
- Python: the vendored `schema.json` equals schema `v1.2.0` from 0.67b0 (SDK 1.46.0); 0.66bN
  vendors `v1.1.0` and targets `"1.1"`.
- Ruby: the 0.3.0 gem's `generated_constants.rb` names schema `v1.0.0-rc.3`; `file_format` is only
  copied into the model.
- .NET auto-instrumentation: `docs/file-based-configuration.md` enables it with the flag above and
  reads `OTEL_CONFIG_FILE`; `YamlConfiguration.FileFormat` is never checked.

For a file shared by several runtimes, use the lowest of the selected parsers' target literals (a
newer literal may load with a warning in an older parser but is not supported there), keep to
fields every selected runtime supports (its schema, or for .NET auto-instrumentation its documented
model), and name the runtimes that will warn.

Values hold for the named releases; check the current release before relying on them.
