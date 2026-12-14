# JavaScript/Node.js SDK Setup with Declarative Configuration

Configure the OpenTelemetry SDK in Node.js via declarative YAML. In 0.302.0 the
`@opentelemetry/sdk-config` package (renamed from `@opentelemetry/configuration`, [CHANGELOG@experimental/v0.302.0](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.302.0/experimental/CHANGELOG.md)) parses and validates the YAML file;
`@opentelemetry/sdk-node` applies it during startup.

For the YAML configuration schema, load the `otel-declarative-config` skill.

> **Status**: The `@opentelemetry/sdk-config` package is experimental. The API may change
> between releases.

## Sources of Truth

For YAML schema details, fetch the upstream sources listed in the `otel-declarative-config`
skill. For JS-specific facts:

| Fact | Fetch |
|---|---|
| Latest `@opentelemetry/sdk-config` (named `@opentelemetry/configuration` through 0.301.x) | `npm view @opentelemetry/sdk-config version` |
| Latest `@opentelemetry/sdk-node` | `npm view @opentelemetry/sdk-node version` |
| Latest `@opentelemetry/auto-instrumentations-node` | `npm view @opentelemetry/auto-instrumentations-node version` |
| Released package status at `0.301.2` | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/configuration/README.md` and `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/README.md` |
| SDK declarative startup helper at `0.301.2` | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/src/start.ts` |
| Released file config parser (`file_format` acceptance; `FileConfigFactory.ts` until `0.300.0`) | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/configuration/src/parse.ts` |
| Released file config fixtures | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/configuration/test/fixtures/sdk-config.yaml` |
| Experimental CHANGELOG through `0.301.2` | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/CHANGELOG.md` |
| ESM / CJS preload mechanics at `3.1.1` | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v3.1.1/doc/esm-support.md` |
| Auto-instrumentations register entry point at `0.83.1` (`0.82.0` was the first release on SDK 3.x / API 1.10) | `WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-js-contrib/auto-instrumentations-node-v0.83.1/packages/auto-instrumentations-node/README.md` |
| Node.js getting-started docs | `WebFetch https://opentelemetry.io/docs/languages/js/getting-started/nodejs/` |

## Activation

Set `OTEL_CONFIG_FILE` to a YAML config file, then preload a telemetry startup module
before application code:

```typescript
// instrumentation.ts
import { startNodeSdk } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';

startNodeSdk({
  instrumentations: [getNodeAutoInstrumentations()],
});
```

```bash
export OTEL_CONFIG_FILE=configs/otel.yaml
node --import ./dist/instrumentation.js ./dist/index.js
```

When `OTEL_CONFIG_FILE` is set, `@opentelemetry/sdk-node`'s experimental `startNodeSdk()`
helper parses that path with `@opentelemetry/sdk-config`'s `parseConfigFile()` and uses
the model to configure providers. If `OTEL_CONFIG_FILE` is unset, `startNodeSdk()` builds the
SDK from environment variables itself. If it is set but unreadable or invalid, it logs a
diagnostic error and returns a no-op SDK rather than falling back to env vars. In 0.301.x,
`sdk-node` exports `startNodeSdk()` (`startNodeSDK()` is a deprecated alias) and parses with
`parseConfigFile()`, which never builds a model from environment variables
([`start.ts` at 0.301.x](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/src/start.ts)). With
`OTEL_CONFIG_FILE` set, the file path reads no other SDK environment variables (e.g.
`OTEL_RESOURCE_ATTRIBUTES`, span-limit variables), so resource attributes beyond the SDK defaults
come only from the YAML `resource` block; map them in YAML with `${VAR}` substitution (e.g.
`attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}`). For 0.223.x, see the
[2.x maintenance line](#2x-maintenance-line-0223x).

Use `.yaml` or `.yml` filenames in examples and docs by convention. In 0.301.2,
`parseConfigFile()` does not check the extension; it parses whatever path
`OTEL_CONFIG_FILE` names.

## YAML Config

For the canonical structure, fetch `examples/otel-sdk-config.yaml` (see the
`otel-declarative-config` skill's Sources of Truth), then check the installed
`@opentelemetry/sdk-config` package or its matching source/fixtures for runtime support.
Per the owner record ([`otel-declarative-config` runtime compatibility](../../otel-declarative-config/references/runtime-compatibility.md)),
`@opentelemetry/configuration` 0.301.2 generates its config types from schema v1.1.0, as has
every release since the pinned 0.220.0 line (including the
[2.x maintenance line](#2x-maintenance-line-0223x)), so write `file_format: "1.1"`. It accepts
schema major `1` including `1.0`, warns on newer minor versions such as `"1.2"`, and rejects
other major versions. The value must be a quoted string: an unquoted `1.1` parses as a YAML
number and is rejected.

```yaml
file_format: "1.1"
resource:
  attributes:
    - name: service.name
      value: "${SERVICE_NAME:-my-node-service}"
      type: string
    - name: service.version
      value: "${SERVICE_VERSION:-0.1.0}"
      type: string
    - name: deployment.environment.name
      value: "${NODE_ENV:-development}"
      type: string

# Tracer/meter/logger provider blocks: structure per the canonical example.
```

## Using Tracers and Meters

```typescript
import { trace, metrics } from '@opentelemetry/api';

const SCOPE = 'mycompany.com/myservice';
const tracer = trace.getTracer(SCOPE);
const meter = metrics.getMeter(SCOPE);
```

## ESM vs CommonJS

For ESM projects, use `--import` to ensure instrumentation loads before application code:

```bash
# ESM (3.x / 0.300.0+ need Node.js >=22.15.0; 2.x range under "2.x maintenance line" below)
OTEL_CONFIG_FILE=configs/otel.yaml node --import ./dist/instrumentation.js ./dist/index.js

# CommonJS
OTEL_CONFIG_FILE=configs/otel.yaml node --require ./dist/instrumentation.js ./dist/index.js
```

If the service relies on auto-instrumentation patching modules loaded with `import` — an ESM
app, or (per `doc/esm-support.md` since 3.1.0) a CJS app whose ESM dependencies import an
instrumented package — include the OpenTelemetry loader hook as described in that doc, with
`--import` or `--require` as above:

```bash
node --experimental-loader=@opentelemetry/instrumentation/hook.mjs --import ./dist/instrumentation.js ./dist/index.js
```

The zero-code `@opentelemetry/auto-instrumentations-node/register` entry point starts
`NodeSDK` from environment variables and ignores `OTEL_CONFIG_FILE` (at 0.83.1); use
`startNodeSdk()` when the task specifically needs declarative YAML via `OTEL_CONFIG_FILE`.

## Key API Facts

- **Import order matters**: Telemetry setup must be imported and started before any other application imports. Auto-instrumentation patches modules at require/import time.
- **`@opentelemetry/sdk-node` is experimental**. Its 0.302.0 README documents both `new NodeSDK()` and the newer `startNodeSdk()`, calling `startNodeSdk()` the eventual replacement; the experimental `startNodeSdk()` helper is the only one that reads `OTEL_CONFIG_FILE`, and since 0.301.0 the CHANGELOG calls it a viable replacement for env-based setup (similar, not identical, options). Both handle context manager, propagator, and provider registration automatically.
- **v2.0 migration**: the `Resource` class is not exported. Use `resourceFromAttributes()`, `defaultResource()`, `emptyResource()` instead.
- **2.9.0 / 0.220.0 migration note**: `@opentelemetry/sdk-node` uses `@opentelemetry/sdk-trace`; the `node` and `tracing` namespace re-exports were deprecated and are removed in 0.300.0. Import trace SDK types/classes directly from their packages.
- **2.10.0 / 0.221.0 propagator note**: Selecting `jaeger` through `OTEL_PROPAGATORS` or declarative config emits a deprecation warning. Use `tracecontext`; 0.300.0 removed `jaeger` entirely.
- **3.0.0 / 0.300.0** ([3.x migration guide](https://github.com/open-telemetry/opentelemetry-js/blob/v3.0.0/doc/3.x/migration-guide.md)): requires Node.js >=22.15.0 and `@opentelemetry/api` 1.10.x; pair with `@opentelemetry/auto-instrumentations-node` >=0.82.0 (0.81.x and earlier depend on the 0.22x SDK line).
  - `sdk-trace-base`, `sdk-trace-node` and `sdk-trace-web` are removed in favor of `@opentelemetry/sdk-trace`: `BasicTracerProvider` → `TracerProvider`; span processors take one options object (`new BatchSpanProcessor({ exporter })`); it does not read `OTEL_TRACES_SAMPLER*`, `OTEL_BSP_*` or span-limit env vars — use `@opentelemetry/sdk-node` for env/file config.
  - `@opentelemetry/api-logs` is folded into `@opentelemetry/api`.
  - `propagator-jaeger` and `exporter-jaeger` are removed (use W3C TraceContext / OTLP).
  - Deep imports such as `<pkg>/build/src/...` fail with `ERR_PACKAGE_PATH_NOT_EXPORTED`.
  - `NodeSDK` drops the singular `spanProcessor`/`metricReader`/`logRecordProcessor` options (use the plural arrays) and every namespace re-export (`api`, `contextBase`, `core`, `logs`, `metrics`, `node`, `resources`, `tracing`).
- **2.11.0 / 0.222.0 declarative migration note**: `startNodeSDK()` fails fast while creating invalid resource, tracer-provider, meter-provider, or propagator configuration and returns a no-op SDK. This can also affect environment-derived configuration (for 0.223.x, see `OTEL_NODE_RESOURCE_DETECTORS=all` under the [2.x maintenance line](#2x-maintenance-line-0223x)). This does not affect `new NodeSDK()`.
- **3.1.0 / 0.301.0** ([CHANGELOG](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/CHANGELOG.md#03010)): besides the `startNodeSdk()` / `parseConfigFile()` API under [Activation](#activation):
  - `new NodeSDK()` adds `os` and `serviceinstance` to its default resource detectors, so `os.*` and `service.instance.id` appear without `OTEL_NODE_RESOURCE_DETECTORS`.
  - Without `OTEL_CONFIG_FILE`, `startNodeSdk()` accepts only the spec detector names `host`, `process`, `service` (the default; `all` means these three) and warns and skips others, such as `NodeSDK`'s `os`, `serviceinstance` and `env` (`host` and `service` cover their attributes); a config-file `container` detector is likewise skipped.
  - Env-based setup (`new NodeSDK()`, or `startNodeSdk()` without `OTEL_CONFIG_FILE`) reads span limits from `OTEL_EVENT_ATTRIBUTE_COUNT_LIMIT` / `OTEL_LINK_ATTRIBUTE_COUNT_LIMIT`; the CHANGELOG lists the deprecated fallbacks. The file path uses YAML `tracer_provider.limits` and top-level `attribute_limits` instead (see [Activation](#activation)).
  - Pair with `@opentelemetry/auto-instrumentations-node` 0.83.x: 0.82.x depends on `sdk-node` `^0.300.0`, 0.83.x on `^0.301.0`.

### 2.x maintenance line (0.223.x)

At [`experimental/v0.223.2`](https://github.com/open-telemetry/opentelemetry-js/tree/experimental/v0.223.2/experimental/packages):

- `@opentelemetry/sdk-node` exports only `startNodeSDK()`, which builds its model with
  `createConfigFactory()`, and declares Node.js `^18.19.0 || >=20.6.0`.
- `@opentelemetry/configuration` generates its config types from schema v1.1.0; its
  `FileConfigFactory` does not check the file extension.
- `OTEL_NODE_RESOURCE_DETECTORS=all` includes the unsupported declarative `container` detector, so
  `startNodeSDK()` returns a no-op SDK.
