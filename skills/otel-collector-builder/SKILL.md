---
name: otel-collector-builder
description: Build custom OpenTelemetry Collector distributions with OCB (OpenTelemetry Collector Builder). Use when authoring or debugging a builder manifest (builder.yaml), choosing component and provider versions, building a collector that bundles a custom or out-of-distribution component, setting up CI or Docker builds of a distribution, or troubleshooting OCB build failures. Triggers on "ocb", "collector builder", "custom collector distribution", "builder manifest", "builder-config", and version-mismatch errors from OCB builds.
---

# OpenTelemetry Collector Builder (OCB)

OCB generates and compiles a custom Collector binary from a YAML manifest that lists exactly the components to include. Source of truth: [cmd/builder](https://github.com/open-telemetry/opentelemetry-collector/tree/main/cmd/builder) in opentelemetry-collector.

Use OCB when the stock `otelcol`/`otelcol-contrib` distributions don't fit: you need a component that ships in no distribution, a private/local component, or a slimmer binary with only the components you run.

This skill covers building the distribution. For configuring individual components, see `otel-collector`; for writing a new component, see the component-authoring guidance; for generating test traffic against the built binary, see `otel-telemetrygen`.

## Workflow

1. **Install OCB** at the version matching your target Collector version (see [Install](#install)).
2. **Write the manifest** — `dist:` block plus component lists. Start from the [minimal manifest](#minimal-manifest); full key reference in [references/manifest.md](references/manifest.md).
3. **Align versions.** Core components share one `v0.x.0` version, contrib components follow the same minor, and confmap providers plus core modules in the `stable` set (`otlpreceiver` since v0.167.0) use the paired stable `v1.y.0`. Getting this wrong is the #1 build failure — see [Version alignment](#version-alignment) for the contrib patch and `stable-base` rules.
4. **Build** with `ocb --config=builder.yaml` (binary is named `builder` when installed via `go install`). CI, Docker, multi-arch, and local-component workflows are in [references/workflows.md](references/workflows.md).
5. **Verify**: run `./dist/<name> validate --config=<collector-config>.yaml`, then start it and send test data (`otel-telemetrygen` skill). If the build fails, see [references/troubleshooting.md](references/troubleshooting.md).

## Install

Pick the OCB version equal to the Collector core version you're targeting; the [release pairings](#release-pairings) show which releases have a binary.

```bash
# Release binary (named ocb): https://github.com/open-telemetry/opentelemetry-collector-releases/releases?q=cmd/builder
# Go install (binary is named `builder`, not `ocb`):
go install go.opentelemetry.io/collector/cmd/builder@v0.167.0
```

The commands below use `ocb`, the release binary name. If you install with
`go install`, invoke the same commands as `builder ...` instead.

`ocb init` (experimental) scaffolds a new distribution repo — manifest, Makefile, sample config, README — in `--path` (default `.`).

## Minimal manifest

```yaml
# builder.yaml
dist:
  name: otelcol-custom
  description: Custom OpenTelemetry Collector distribution
  output_path: ./dist
  version: 1.0.0

receivers:
  - gomod: go.opentelemetry.io/collector/receiver/otlpreceiver v1.73.0   # stable since v0.167.0

processors:
  - gomod: go.opentelemetry.io/collector/processor/memorylimiterprocessor v0.167.0

exporters:
  - gomod: go.opentelemetry.io/collector/exporter/otlpexporter v0.167.0
  - gomod: go.opentelemetry.io/collector/exporter/debugexporter v0.167.0

providers:
  - gomod: go.opentelemetry.io/collector/confmap/provider/fileprovider v1.73.0
  - gomod: go.opentelemetry.io/collector/confmap/provider/envprovider v1.73.0
```

`batchprocessor` still builds but is deprecated since v0.167.0 and logs a migration warning at startup.

**`providers:` semantics.** Omitting the key entirely keeps OCB's built-in default set (env, file, http, https, yaml at the paired stable version). But setting `providers:` at all **replaces** that set. The generated Collector defaults `conf_resolver.default_uri_scheme` to `env`, so an explicit list without `envprovider` fails configuration validation unless you set another included provider as the default. Either omit the key, or include `envprovider` plus every scheme the collector's config will use.

Contrib components use the same list syntax:

```yaml
processors:
  - gomod: github.com/open-telemetry/opentelemetry-collector-contrib/processor/tailsamplingprocessor v0.167.0
```

## Version alignment

Three version streams exist and must be paired:

| Stream | Modules |
|--------|---------|
| `v0.x.0` | OCB itself, core components in core's `beta` module set (`go.opentelemetry.io/collector/...`), contrib components in contrib's `contrib-base` module set |
| `v1.y.0` (stable) | confmap providers (`confmap/provider/...`), core components in core's `stable` set (`receiver/otlpreceiver` since v0.167.0), other 1.x modules (pdata, etc.) |
| contrib `v1.x` (stable) | contrib modules in contrib's `stable-base` module set (`processor/k8sattributesprocessor`; `processor/transformprocessor` since v0.167.0) |

### Release pairings

Values hold for the named releases; check the current release before relying on them. The examples in this skill pin the `v0.167.0` row. The Go version a build needs is the highest `go` directive among the manifest's modules at that tag: OCB and core need Go 1.26.0+, but some contrib `v0.167.0` modules declare newer (`prometheusreceiver` `go 1.26.7`; `resourcedetectionprocessor` and the Datadog components `go 1.26.9`).

| Release (OCB, core) | Core `stable` (providers; `otlpreceiver` from v0.167.0) | Contrib `contrib-base` → `stable-base` (`k8sattributesprocessor`) | Prebuilt OCB binary and image |
|---|---|---|---|
| `v0.167.0` | `v1.73.0` (`otlpreceiver` has no `v0.167.0` tag) | `v0.167.0` → `v1.6.0` (`transformprocessor` too; no `v0.167.0` tag) | published as `0.167.0` |
| `v0.166.0` | `v1.72.0` (`otlpreceiver` still `v0.166.0`) | `v0.166.0` → `v1.5.0` | published as `0.166.0` |
| `v0.165.0` | `v1.71.0` | `v0.165.0` → `v1.4.0`; patch `v0.165.1` → `v1.4.1` | published as `0.165.0` |
| `v0.164.0` | `v1.70.0` | `v0.164.1` → `v1.3.1` (not `v0.164.0`; see [troubleshooting](references/troubleshooting.md#version-mismatches)) | published as `0.164.0` |

Evidence at each tag: providers and stable core components in [`cmd/builder/internal/config/default.yaml`](https://github.com/open-telemetry/opentelemetry-collector/blob/cmd/builder/v0.167.0/cmd/builder/internal/config/default.yaml) (authoritative) and core `versions.yaml`; `stable-base` is the `processor/k8sattributesprocessor/v1.x` tag on the contrib release commit (contrib `versions.yaml` can lag); collector-releases manifests; `cmd/builder/go.mod` and each contrib module's `go.mod` at the contrib tag (Go versions); Docker Hub.

Rules:

- Use the **same `v0.x.0`** for OCB and every core `beta` component, and the paired `v1.y.0` for core `stable` components. Contrib components use the same minor, optionally a contrib patch (`v0.x.1`, which has no core counterpart; even `--skip-strict-versioning=false` compares only major.minor). Contrib modules in the `stable-base` set use the `v1.x` tagged with that contrib release, never `v0.x.y` (no such tag exists). A module that moves to a stable set stops getting `v0.x` tags, so check its tags when upgrading. The `otelcol-contrib` manifest of the matching collector-releases tag shows the pairing.
- Take providers and stable core components from the release's embedded `default.yaml`, not a guess.
- Versions require the `v` prefix (`v0.167.0`, not `0.167.0`).
- `--skip-strict-versioning` defaults to `true`, so mismatches surface as Go module resolution errors, not friendly OCB errors. Align versions up front instead of debugging `go mod tidy` output.

## Build commands and flags

```bash
ocb --config=builder.yaml                                  # full build: generate + go mod tidy + compile
ocb --config=builder.yaml --skip-compilation               # generate sources only (two-stage CI)
ocb --config=builder.yaml --skip-generate --skip-get-modules  # compile pre-generated sources untouched
```

| Flag | Default | Purpose |
|------|---------|---------|
| `--config` | embedded default manifest | Manifest path. With no `--config`, OCB builds `otelcorecol`, a minimal test-only distribution. |
| `--skip-generate` | `false` | Don't regenerate Go sources |
| `--skip-compilation` | `false` | Generate sources, don't compile |
| `--skip-get-modules` | `false` | Don't run `go mod tidy`/downloads. Since v0.154.0 also leaves `go.mod` unregenerated. |
| `--skip-strict-versioning` | `true` | Set to `false` to make OCB verify resolved versions against the manifest |
| `--ldflags` / `--gcflags` | — | Extra `go build` flags |
| `--verbose` | `false` | Log the underlying Go commands |

Generated output in `output_path`: `main.go`, `components.go`, `main_others.go`, `main_windows.go`, `go.mod`, `go.sum`, and the compiled binary named `dist.name` (`.exe` appended for Windows targets). By default binaries are stripped (`-s -w`); set `dist.debug_compilation: true` for Delve-friendly builds.

## Reference files

- [references/manifest.md](references/manifest.md) — every manifest key: `dist:` fields, component spec (`gomod`/`import`/`name`/`path`), providers, `replaces`, `excludes`, `conf_resolver`, `telemetry`
- [references/workflows.md](references/workflows.md) — local component development, CI two-stage builds, Docker and multi-arch builds, relationship to `opentelemetry-collector-releases`
- [references/troubleshooting.md](references/troubleshooting.md) — version mismatches, module conflicts, CGO, missing providers, runtime failures
