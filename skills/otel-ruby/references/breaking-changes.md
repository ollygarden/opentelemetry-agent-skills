# Ruby upgrade and breaking-change review

## Inventory the locked graph

```sh
bundle list | rg 'opentelemetry'
bundle outdated --strict | rg 'opentelemetry'
bundle info opentelemetry-sdk
```

Review the `Gemfile.lock`, not only direct dependencies. Core, semantic conventions, exporters,
experimental signals, and each contrib instrumentation gem publish independently.

## Classify each changed gem

| Group | Typical gems | Review focus |
|---|---|---|
| Stable tracing | `opentelemetry-api`, `opentelemetry-sdk` | API/SDK changelogs, Ruby minimum, sampler/processor behavior |
| Trace export | `opentelemetry-exporter-otlp` | protocol, endpoint construction, TLS, headers, retries |
| Experimental metrics | `opentelemetry-metrics-*`, `opentelemetry-exporter-otlp-metrics` | every minor release may break API, aggregation, cardinality, exemplars, temporality |
| Experimental logs | `opentelemetry-logs-*`, `opentelemetry-exporter-otlp-logs` | every minor release may break API, limits, processors, event fields |
| Contrib | `opentelemetry-instrumentation-*`, propagators, resource detectors | target-gem compatibility, Ruby minimum, span names/attributes, options |
| Semantic conventions | `opentelemetry-semantic_conventions` | generated constants, stability namespace, emitted-schema migration |

Do not align versions by number across groups. A valid bundle can contain `1.x` tracing gems and
different `0.x` metrics, logs, exporter, and instrumentation versions.

## Ruby and target-library compatibility

Check both core and contrib requirements. Current core and relevant contrib releases require Ruby
3.3 or newer, but an older locked release may have a different range. Rails instrumentation
`0.42.0` additionally requires Rails 7.1 or newer. Each instrumentation gemspec constrains the
framework/client versions it supports. Upgrade Ruby, Rails, or a client library and its OTel
instrumentation as one compatibility decision.

## Behavioral review

Read every changed gem's changelog from the old locked version through the proposed one. Search for:

- `BREAKING CHANGE`, minimum Ruby changes, and removed/deprecated APIs;
- new default exporters or protocols;
- sampler, batch processor, fork, shutdown, and timeout changes;
- metric aggregation, temporality, exemplar, or cardinality changes;
- log attribute-limit and event-field changes;
- semantic-convention migrations and span-name/attribute changes;
- expanded or narrowed target-library version constraints.

Recent examples: metrics API `0.8.0` / SDK `0.19.0` (and SDK `0.18.0` / OTLP metrics exporter
`0.12.0`) are marked `BREAKING CHANGE` for spec alignment and change the internal instrument-creation
signature that custom SDKs or proxies implement; logs API `0.5.0` changes `LoggerProvider#logger` to
keyword arguments (`logger(name:, version: nil)`), so positional calls in custom bridges break; trace
OTLP exporter `0.37.0` changes its default compression (see [setup.md](setup.md#environment-configuration));
metrics API `0.9.0` and logs API `0.6.0` drop `OpenTelemetry.meter_provider` / `logger_provider`, so
API-only code raises `NoMethodError` unless it requires the SDK (metrics SDK `0.20.0`+, logs SDK
`0.8.0`+) or `opentelemetry/metrics/global` / `opentelemetry/logs/global` (older SDKs work through a
deprecation shim); logs API `0.7.0` swaps the `DEBUG2` and `DEBUG3` severity values; metrics SDK
`0.23.0` (`BREAKING CHANGE`) makes view `attribute_keys` filter attributes instead of merging them
in; metrics SDK `0.24.0` (`BREAKING CHANGE`) makes `PeriodicMetricReader#shutdown`/`force_flush`
report `FAILURE`/`TIMEOUT` instead of always `SUCCESS` and calls the exporter's
`shutdown(timeout:)`, so custom push exporters must accept that keyword; metrics SDK `0.24.1`
records asynchronous Sum observations as absolute values, so observable counters and up-down
counters no longer accumulate each observation (sources: the metrics SDK
[CHANGELOG](https://github.com/open-telemetry/opentelemetry-ruby/blob/opentelemetry-metrics-sdk/v0.24.1/metrics_sdk/CHANGELOG.md) and the
[metrics](https://github.com/open-telemetry/opentelemetry-ruby/blob/opentelemetry-metrics-api/v0.10.0/metrics_api/README.md#upgrading-to-090)
and [logs](https://github.com/open-telemetry/opentelemetry-ruby/blob/opentelemetry-logs-api/v0.7.0/logs_api/README.md#upgrading-to-060) API READMEs).
In contrib, `opentelemetry-instrumentation-base` `0.27.0` adds meter and logger accessors and depends
on metrics API `~> 0.9` and logs API `~> 0.6`, so any instrumentation upgrade can pull those
experimental API gems into the lockfile; Logger instrumentation `0.5.0` (`BREAKING CHANGE`) emits
through that base logger and requires base `~> 0.27`. Net::HTTP `0.30.0` and HTTP (`http` gem)
`0.31.0` call that meter accessor in their default stable mode but still allow base `~> 0.25`; with
an older locked base they fail to install (logged error, no client spans), so update base with them.

Evidence: Net::HTTP `v0.30.0`
[gemspec](https://github.com/open-telemetry/opentelemetry-ruby-contrib/blob/opentelemetry-instrumentation-net_http/v0.30.0/instrumentation/net_http/opentelemetry-instrumentation-net_http.gemspec)
and [`instrumentation.rb`](https://github.com/open-telemetry/opentelemetry-ruby-contrib/blob/opentelemetry-instrumentation-net_http/v0.30.0/instrumentation/net_http/lib/opentelemetry/instrumentation/net/http/instrumentation.rb);
HTTP `v0.31.0`
[gemspec](https://github.com/open-telemetry/opentelemetry-ruby-contrib/blob/opentelemetry-instrumentation-http/v0.31.0/instrumentation/http/opentelemetry-instrumentation-http.gemspec)
and [`instrumentation.rb`](https://github.com/open-telemetry/opentelemetry-ruby-contrib/blob/opentelemetry-instrumentation-http/v0.31.0/instrumentation/http/lib/opentelemetry/instrumentation/http/instrumentation.rb);
base `v0.27.0` [CHANGELOG](https://github.com/open-telemetry/opentelemetry-ruby-contrib/blob/opentelemetry-instrumentation-base/v0.27.0/instrumentation/base/CHANGELOG.md).

For contrib, inspect the released gem's README, gemspec, and tests when the changelog does not fully
describe emitted telemetry.

## Verification path

1. Run `bundle update <explicit OTel gems>` rather than a broad unrelated update.
2. Inspect `git diff -- Gemfile Gemfile.lock` and explain every changed OTel/transitive gem.
3. Run the repository's tests and boot checks on each supported Ruby/framework combination.
4. Exercise representative requests, database calls, and jobs against a disposable OTLP receiver.
5. Compare span names, attributes, parentage, metrics temporality/cardinality, logs, and shutdown.
6. Audit dashboards, alerts, sampling rules, and Collector processors for renamed telemetry.

Sources: [core changelogs](https://github.com/open-telemetry/opentelemetry-ruby),
[contrib changelogs](https://github.com/open-telemetry/opentelemetry-ruby-contrib), and
[OpenTelemetry Ruby releases](https://github.com/open-telemetry/opentelemetry-ruby/releases).
