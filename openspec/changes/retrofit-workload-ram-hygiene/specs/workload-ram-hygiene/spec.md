# Spec Delta

## ADDED Requirements

### Requirement: Shared local TrueCharts-based charts disable default Memory mounts
Local Helm charts in `charts/` that depend on the TrueCharts `common` library SHALL override `persistence.tmp`, `persistence.varlogs`, and `persistence.varrun` to `type: emptyDir` with `medium: ""` and static `mountPath` values in their default `values.yaml`.

#### Scenario: Rendering a release of a local TrueCharts-based chart
- **WHEN** `helm template` renders `charts/generic-npm` (or any future local TrueCharts-based chart) with default values
- **THEN** the rendered `tmp`, `varlogs`, and `varrun` volumes are `emptyDir: {}` without `medium: Memory`

### Requirement: Existing live TrueCharts workloads eliminate unintended Memory mounts
All active TrueCharts-based `Deployment` and `StatefulSet` workloads managed by this repository SHALL override `persistence.tmp`, `persistence.varlogs`, and `persistence.varrun` to disk-backed `emptyDir` (`medium: ""`) with static `mountPath` values, unless a specific volume qualifies as a documented exception.

#### Scenario: Cluster-wide audit after retrofit rollout
- **WHEN** an operator runs the documented read-only `kubectl` audit command across all namespaces after all batches are reconciled
- **THEN** no managed `Deployment` or `StatefulSet` reports `tmp`, `varlogs`, or `varrun` under `emptyDir.medium: Memory`, leaving only documented exceptions (`devshm`, ephemeral secret/token/cert projections, and explicitly justified bounded mounts such as `infrastructure/cloudflare-ddns` `config`)
