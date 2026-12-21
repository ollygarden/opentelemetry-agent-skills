# Registry Authoring

Authoritative schema reference: [`schemas/semconv-syntax.v2.md`](https://github.com/open-telemetry/weaver/blob/main/schemas/semconv-syntax.v2.md) in the Weaver repo. Use this file as a quick map; do not duplicate field tables.

## Layout

```
telemetry/registry/
├── manifest.yaml          # required
├── attributes.yaml        # optional
├── metrics.yaml           # optional
├── spans.yaml             # optional
├── events.yaml            # optional
└── entities.yaml          # optional
```

Files other than `manifest.yaml` are discovered by their `file_format: definition/2` header and the top-level array key (`attributes`, `metrics`, `spans`, ...).

## `manifest.yaml`

Minimal example:

```yaml
file_format: definition_manifest/2.0
schema_url: https://example.com/schemas/ecommerce/0.1.0
description: "Telemetry conventions for the ecommerce monolith"
stability: development
```

`file_format: definition_manifest/2.0` is required (version support and legacy fields: [version compatibility](ci-integration.md#version-compatibility)). `schema_url` is required and must follow the OTel schema URL format `http[s]://host/path/<version>`. The registry name is derived from the path (`example.com/schemas/ecommerce`) and the version from the final segment (`0.1.0`) — bump that segment on any schema change. Pick a stable URL even if it does not yet resolve. `description`, `stability`, and `dependencies` are optional. Dependency entries require `schema_url` and may add `registry_path` for the local, archive, or Git location; a legacy v1 manifest may instead identify a dependency by `name` plus `registry_path`. Weaver v0.28.0 does not fail without a manifest (`check` only logs `No registry manifest found`; `diff` reports both versions as `unknown`), so treat that log line as an error.

## Attributes

```yaml
file_format: definition/2

attributes:
  - key: ecommerce.user.id
    type: string
    stability: stable
    brief: "Identifier of the customer performing the operation."
    examples: ['user-9f3a', 'user-1c2d']

  - key: ecommerce.customer.tier
    type: string
    stability: stable
    brief: "Customer tier used when the order was placed."
    examples: ['standard', 'premium']

  - key: ecommerce.order.id
    type: string
    stability: stable
    brief: "Identifier of the order being processed."
    examples: ['order-8f2a', 'order-4d1c']

  - key: ecommerce.warehouse.id
    type: string
    stability: development
    brief: "Identifier of the warehouse fulfilling the order."
    examples: ['warehouse-1', 'warehouse-2']

  - key: ecommerce.payment.method
    type:
      members:
        - id: credit_card
          value: credit_card
          stability: stable
          brief: "Credit or debit card"
        - id: paypal
          value: paypal
          stability: stable
          brief: "PayPal account"
    stability: stable
    brief: "Payment method selected by the customer."
```

Notes:
- Required fields: `key`, `type`, `stability`, `brief`.
- Primitive `type` values: `string`, `int`, `double`, `boolean`, plus their `[]` array variants.
- Enum types use the `members` form. Semantic-convention enums are open by definition — values outside the listed `id`s are allowed (the `allow_custom_values` flag is removed). Since v0.25.0, omitting a member `value` defaults it to the member `id` as a string; otherwise the explicit `value` type (`string`/`int`/`boolean`) determines the attribute type. The v2 syntax guide requires member `stability`; v0.28.0 does not diagnose a missing one, so add it yourself.
- Provide `examples` for non-enum strings; it improves generated docs and helps reviewers.

## Metrics

```yaml
file_format: definition/2

metrics:
  - name: ecommerce.orders.processing.duration
    instrument: histogram
    unit: s
    stability: stable
    requirement_level: recommended
    brief: "End-to-end duration of processing a single order."
    attributes:
      - ref: ecommerce.payment.method
        requirement_level: required
      - ref: ecommerce.customer.tier
        requirement_level: recommended

  - name: ecommerce.orders.active
    instrument: updowncounter
    unit: "{order}"
    stability: stable
    requirement_level: recommended
    brief: "Number of orders currently being processed."

  - name: ecommerce.products.inventory.value
    instrument: gauge
    unit: "USD"
    stability: stable
    requirement_level: recommended
    brief: "Current value of products currently in stock, in USD."
```

Notes:
- `instrument` is one of `counter`, `updowncounter`, `histogram`, `gauge`.
- Counter and UpDownCounter names should not append `_total`.
- Duration instruments should use `s`. Bucket boundaries scale accordingly (e.g. `0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5`).
- Signal-level `requirement_level` (as in these `v0.28.0` examples) is `recommended` or `opt_in`; on `v0.28.0` omitting it draws a "will be required in the future" warning (an error under `--future`). `v0.30.0` removes it: setting it is ignored with a warning (an error under `--future`), so drop the signal-level lines when moving to `v0.30.0` ([version compatibility](ci-integration.md#version-compatibility)). This field is separate from each attribute reference's requirement level.
- `attributes:` here are by `ref` only. Declare attributes once in `attributes.yaml` and reference them across metrics, spans, and events.
- Attribute references cannot set `stability` or `deprecated` in v2; those fields come from the referenced definition.

## Spans

```yaml
file_format: definition/2

spans:
  - type: ecommerce.order.process
    kind: internal
    stability: stable
    requirement_level: recommended
    name:
      note: "ecommerce.order.process"
    brief: "Process a single customer order end-to-end."
    attributes:
      - ref: ecommerce.user.id
        requirement_level: required
        sampling_relevant: true
      - ref: ecommerce.payment.method
        requirement_level: required
        sampling_relevant: true
      - ref: ecommerce.order.id
        requirement_level: recommended
```

Notes:
- Required fields: `type`, `kind`, `stability`, `brief`, and a structured `name: { note: "..." }`.
- `kind`: one of `client`, `server`, `producer`, `consumer`, `internal`.
- For internal business spans with static names, put the dotted type identifier in `name.note` and render the resolved `span.name.note` string at runtime.
- Upstream OTel HTTP/db/messaging spans use `{action} {target}` patterns derived from attributes — those should not appear in an org-local registry.
- `sampling_relevant: true` flags attributes that the SDK should make available at sampling time.
- Signal-level `requirement_level` also applies to events and entities on `v0.28.0`; `v0.30.0` removes it there too.

## Entities

```yaml
file_format: definition/2

entities:
  - type: ecommerce.warehouse
    stability: development
    requirement_level: recommended
    brief: "A physical or virtual warehouse fulfilling orders."
    identity:
      - ref: ecommerce.warehouse.id
```

Entities describe resource-like things your telemetry is *about* (named `resource` before v0.15.0; use `entity`). An entity uses `type`, not `id`, and must have a non-empty `identity` list; optional non-identifying attributes go under `description`. The same attribute cannot appear in both lists. Most application registries won't need one: OTel's built-in resource entities (`service`, `host`, `k8s.*`, ...) already cover the common cases. Add an org-local entity only when you have a first-class domain concept that spans can attach attributes to but that isn't itself a span, metric, or event.

## What does NOT belong in your local registry

Boundary domains owned by upstream OTel semconv:
- `http`, `db`, `messaging`, `rpc`, `network`, `gen-ai`, ...

Reference the language SDK's semconv package for these (e.g. `go.opentelemetry.io/otel/semconv/v1.X.0`) until upstream is pulled in as a manifest dependency. Redeclaring them locally creates a maintenance burden and silently diverges from the ecosystem.

## Validation

Fast feedback loop:

```
weaver registry check --v2 -r ./telemetry/registry/
```

Expected diagnostic noise through `v0.28.0`: `File format definition/2 is not yet stable` (a warning for each custom v2 definition file). This is normal; its status by Weaver version is in [version compatibility](ci-integration.md#version-compatibility). Through `v0.28.0`, `--future` elevates that format warning to an error, so it cannot be used for a custom `definition/2` registry; `v0.30.0` no longer emits the warning.
