# Builder Manifest Reference

Every key OCB accepts in `builder.yaml`, as defined by the `Config` struct in [cmd/builder/internal/builder/config.go](https://github.com/open-telemetry/opentelemetry-collector/blob/main/cmd/builder/internal/builder/config.go).

## Contents

- [Top-level structure](#top-level-structure)
- [dist: distribution settings](#dist-distribution-settings)
- [Component specification](#component-specification)
- [providers and converters](#providers-and-converters)
- [conf_resolver](#conf_resolver)
- [telemetry](#telemetry)
- [replaces and excludes](#replaces-and-excludes)
- [Name collisions](#name-collisions)
- [Full example](#full-example)

## Top-level structure

```yaml
dist: {}          # distribution settings (see below)
receivers: []     # component lists — all five use the same module spec
processors: []
exporters: []
extensions: []
connectors: []
providers: []     # confmap providers (file, env, http, https, yaml)
converters: []    # confmap converters (rarely needed; no in-tree modules)
telemetry: {}     # single module (not a list): custom telemetry provider, advanced
conf_resolver: {} # default_uri_scheme
replaces: []      # go.mod replace directives
excludes: []      # go.mod exclude directives
```

## dist: distribution settings

| Key | Default | Purpose |
|-----|---------|---------|
| `module` | `go.opentelemetry.io/collector/cmd/builder` | Go module path of the generated distribution. Set it to your own path (`github.com/myorg/otelcol-custom`). Since v0.166.0 an invalid module path fails with `invalid dist.module`. |
| `name` | empty | Binary name. Set it explicitly for a usable custom manifest. Since v0.166.0 it must be a plain file name: `.`, `..`, `/`, `\` or control characters fail with `invalid dist.name, it must be a plain file name`. |
| `description` | empty | Shown in the `components` build information. |
| `output_path` | temporary `otelcol-distribution*` directory | Where sources and the binary are written. Set an explicit project-relative or absolute path for persistent output. |
| `version` | empty | Your distribution's version, shown in `--version`. Independent of the Collector version. |
| `go` | `go` from PATH | Path to the Go binary used for the build. |
| `debug_compilation` | `false` | `true` keeps symbols and disables optimizations (`gcflags all=-N -l`) for Delve. Default builds strip symbols (`-s -w`). |
| `cgo_enabled` | `false` | Sets `CGO_ENABLED=1` for components needing native libraries. |
| `build_tags` | empty | Comma-separated Go build tags. |
| `use_absolute_replace_paths` | `false` | See below. |
| `resource.detection.detectors` | empty (all detectors compiled in) | Since v0.163.0. List of detector names from OCB's known list (`- env:`, `- system:`), which uses build-tag spellings: `aws_ec2`, `aws_eks`, `azure_aks`, `openstack_nova`, not the processor's `ec2`, `eks`, `aks`, `nova`; OCB adds an `omit_detector_<name>` build tag for every other known detector. An unknown name fails with `unknown resource detector`. |

**`use_absolute_replace_paths` (v0.151.0 breaking change):** when a component uses `path:` or a `replaces` entry points at a local directory, OCB writes a `replace` directive into the generated `go.mod`. Since v0.151.0 those paths are **relative** to `output_path` by default, making the generated tree portable (committable, buildable on another machine). Set `true` to restore the pre-v0.151.0 absolute-path behavior.

## Component specification

`receivers`, `processors`, `exporters`, `extensions`, and `connectors` all take the same module spec:

```yaml
receivers:
  - gomod: github.com/myorg/myreceiver v0.1.0   # required: "<module-path> <version>"
    import: github.com/myorg/myreceiver          # optional: import path if != module path
    name: myreceiver                             # optional: package alias in generated code
    path: ../myreceiver                          # optional: local dir; emits a replace directive
```

- `gomod` is required; version needs the `v` prefix. Since v0.166.0 OCB validates the module spec up front: `gomod` must be a valid module path plus at most one version, `import` a valid import path, and `name` a valid Go identifier, or the build fails with `invalid gomod specification for module`, `invalid import path for module`, or `invalid name for module`.
- `import` defaults to the `gomod` path — needed only when the factory package lives in a subpackage of the module.
- `path` makes OCB build against a local checkout instead of downloading; the `gomod` version is still required syntactically.

## providers and converters

Providers implement config URI schemes. The built binary can only load config through schemes whose provider is compiled in:

```yaml
providers:
  - gomod: go.opentelemetry.io/collector/confmap/provider/fileprovider v1.73.0   # file: and bare paths
  - gomod: go.opentelemetry.io/collector/confmap/provider/envprovider v1.73.0    # env: (${env:VAR})
  - gomod: go.opentelemetry.io/collector/confmap/provider/httpprovider v1.73.0   # http://
  - gomod: go.opentelemetry.io/collector/confmap/provider/httpsprovider v1.73.0  # https://
  - gomod: go.opentelemetry.io/collector/confmap/provider/yamlprovider v1.73.0   # yaml: (inline YAML)
```

Providers version on the stable `v1.y.0` stream. Examples in this file pin the `v0.167.0` row of the release pairings in SKILL.md's version-alignment section.

**Default behavior:** when `providers:` is omitted, OCB includes all five providers above at its built-in stable version (the manifest is unmarshaled over a default config that pre-populates them). Setting `providers:` **replaces** the whole default set. With the default `conf_resolver`, `envprovider` is required even when the config has no environment references; omitting it fails with `DefaultScheme not found in providers list`. A common explicit base is `fileprovider` + `envprovider`.

`converters:` accepts the same module spec and hooks confmap converters into config resolution. Core and contrib ship no standalone converter modules (env expansion is part of confmap core, and `expandconverter` is removed); the key is only useful for custom converters.

## conf_resolver

```yaml
conf_resolver:
  default_uri_scheme: env   # scheme applied to bare ${VAR} references
```

When unset, the generated collector falls back to `env` at runtime, so `${VAR}` behaves as `${env:VAR}` and `envprovider` must be present. Setting any other scheme here requires the matching provider to be in `providers:` — the binary errors at startup otherwise.

## telemetry

Advanced, single module (not a list). Overrides the collector's internal-telemetry SDK provider — only needed for unusual targets (e.g. Wasm). If omitted, `otelconftelemetry` from `go.opentelemetry.io/collector/service` is used:

```yaml
telemetry:
  gomod: go.opentelemetry.io/collector/service v0.167.0
  import: go.opentelemetry.io/collector/service/telemetry/otelconftelemetry
```

## replaces and excludes

Passed through to the generated `go.mod`:

```yaml
replaces:
  - github.com/old/module => github.com/new/module v2.0.0     # swap a module
  - github.com/pinned/module => github.com/pinned/module v1.5.0  # pin a version
  - github.com/myorg/internal => ../internal                   # local path

excludes:
  - github.com/broken/module v0.5.0
```

Local paths in `replaces` follow the same relative/absolute encoding as `path:` (see `use_absolute_replace_paths`).

## Name collisions

Two components whose modules end in the same package name collide in the generated imports; OCB auto-suffixes (`processor`, `processor2`). Set explicit `name:` values instead so `components.go` stays readable:

```yaml
processors:
  - gomod: github.com/org-a/processor v1.0.0
    name: orgaprocessor
  - gomod: github.com/org-b/processor v1.0.0
    name: orgbprocessor
```

## Full example

```yaml
dist:
  module: github.com/acme/otelcol-acme
  name: otelcol-acme
  description: ACME production Collector
  output_path: ./dist
  version: 2.1.0

receivers:
  - gomod: go.opentelemetry.io/collector/receiver/otlpreceiver v1.73.0
  - gomod: github.com/open-telemetry/opentelemetry-collector-contrib/receiver/prometheusreceiver v0.167.0

processors:
  - gomod: go.opentelemetry.io/collector/processor/memorylimiterprocessor v0.167.0
  - gomod: github.com/open-telemetry/opentelemetry-collector-contrib/processor/transformprocessor v1.6.0

exporters:
  - gomod: go.opentelemetry.io/collector/exporter/otlpexporter v0.167.0
  - gomod: go.opentelemetry.io/collector/exporter/debugexporter v0.167.0

extensions:
  - gomod: github.com/open-telemetry/opentelemetry-collector-contrib/extension/healthcheckv2extension v0.167.0
  - gomod: go.opentelemetry.io/collector/extension/zpagesextension v0.167.0

connectors:
  - gomod: github.com/open-telemetry/opentelemetry-collector-contrib/connector/spanmetricsconnector v0.167.0

providers:
  - gomod: go.opentelemetry.io/collector/confmap/provider/fileprovider v1.73.0
  - gomod: go.opentelemetry.io/collector/confmap/provider/envprovider v1.73.0
  - gomod: go.opentelemetry.io/collector/confmap/provider/httpsprovider v1.73.0

replaces:
  - github.com/acme/private-exporter => ../private-exporter
```
