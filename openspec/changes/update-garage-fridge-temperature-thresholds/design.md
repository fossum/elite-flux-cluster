# Design

## Context

`apps/home/garage-fridge/app/dashboard.yaml` defines `ConfigMap/grafana-dashboard-garage-fridge` (`namespace: home`, label `grafana_dashboard: "1"`), which embeds a Grafana schema v39 dashboard JSON (`garage-fridge-temperature.json`, currently `"version": 4`). Panels `id: 1` (`Fridge Temperature`) and `id: 2` (`Freezer Temperature`) are Grafana `stat` panels configured with `options.colorMode: "background"`, `fieldConfig.defaults.unit: "fahrenheit"`, `fieldConfig.defaults.color.mode: "thresholds"`, and `fieldConfig.defaults.thresholds.mode: "absolute"`. See `proposal.md` for motivation and `specs/garage-fridge-dashboard/spec.md` for the required threshold behavior.

## Goals / Non-Goals

**Goals:**
- Encode two-sided freeze and warm threshold color bands on Panel `id: 1` and tightened warming bands on Panel `id: 2` using standard Grafana `thresholds.steps`.
- Keep the dashboard declarative, GitOps-managed via FluxCD, and free of extra queries, transformations, or value mappings.

**Non-Goals:**
- Modifying PostgreSQL SQL queries, sensor ingestion, or Prometheus/Grafana alerting rules.
- Altering units (`fahrenheit`) or thresholds on Panels `id: 3` (`Garage Ambient Temperature`), `id: 4` (`Temperature History`), `id: 5` (`Recent Readings`), or `id: 6` (`Time Since Last Reading`).

## Decisions

### Decision 1: Ordered ascending `thresholds.steps` with repeated color tokens for two-sided Fridge bounds
- **Choice**: Configure Panel `id: 1` `fieldConfig.defaults.thresholds.steps` as five ascending steps (`null: red`, `31: yellow`, `34: green`, `40: yellow`, `45: red`) and Panel `id: 2` as three ascending steps (`null: green`, `10: yellow`, `15: red`).
- **Rationale**: Grafana evaluates `thresholds.steps` in ascending order and applies the highest step where `step.value <= reading`, treating `value: null` as `-Infinity`. Repeating `"red"` and `"yellow"` across ordered steps natively produces symmetric cold/warm warning and critical zones within Grafana's standard threshold model.
- **Alternatives considered**: Using Grafana `fieldConfig.defaults.mappings` (`range` value mappings) instead of `thresholds.steps` — rejected because `color.mode: "thresholds"` and `stat` background coloring already rely on `thresholds.steps`, and mixing value mappings with threshold colors makes future edits and Grafana UI inspection less consistent.

### Decision 2: Increment embedded dashboard JSON `version` (`4` -> `5`)
- **Choice**: Increment `"version"` in `garage-fridge-temperature.json` from `4` to `5`.
- **Rationale**: Matches prior commits to `apps/home/garage-fridge/app/dashboard.yaml` so Grafana's dashboard sidecar and revision history clearly reflect a new provisioned version.
- **Alternatives considered**: Leaving `"version"` unchanged at `4` — rejected because Flux/sidecar diffs and Grafana revision comparisons benefit from monotonic dashboard versioning.

## Risks / Trade-offs

- **Brief defrost spikes crossing `10 °F` or `15 °F`** → Panel `id: 2` intentionally displays the instantaneous latest reading (`lastNotNull`), while the adjacent `Temperature History` (`id: 4`) time-series panel provides 24-hour context to distinguish short defrost cycles from sustained freezer warming.
- **Embedded JSON syntax error inside a YAML literal block (`|`)** → Mitigated by parsing both the outer YAML manifest and the inner `garage-fridge-temperature.json` payload (and running `kubectl kustomize`) during validation before committing.

## Migration Plan

1. Update `apps/home/garage-fridge/app/dashboard.yaml` (Panels `id: 1`, `id: 2`, and `"version": 5`).
2. Validate outer YAML, embedded JSON, and Kustomize build output locally.
3. Commit and push to Git; reconcile Flux Kustomization `garage-fridge` (`flux reconcile kustomization garage-fridge --with-source`) and let Grafana's sidecar reload `ConfigMap/grafana-dashboard-garage-fridge`.
4. **Rollback**: Revert the Git commit and let Flux reconcile the previous `ConfigMap` revision.
