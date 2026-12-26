# Design

## Context

See [proposal.md](proposal.md) for motivation. This change targets two manifests:

- `apps/infrastructure/observability/app/kube-prometheus-stack.helm-release.yaml` — manages the `flux-health` `PrometheusRule` group via `additionalPrometheusRulesMap`. `kube-state-metrics` is scraped every `30s` (verified from live Prometheus `/api/v1/targets`), so `gotk_resource_info` produces ~30 samples per `15m` window.
- `apps/torrents/flaresolverr/app/helm-release.yaml` — TrueCharts `flaresolverr` chart (`^17.0.0`) with `vpn-addon-config` injecting the `flaresolverr-gluetun` sidecar. Live deployment inspection confirmed:
  - `persistence.config` is `emptyDir: {}` mounted at `/config`, yet TrueCharts emits a `requiredDuringSchedulingIgnoredDuringExecution` `podAffinity` rule matching `truecharts.org/pvc=config`—co-locating `flaresolverr` with 7 stateful `torrents` pods on `elite1` (44 pods vs. 17 on `elite3`).
  - `flaresolverr` container runs with TrueCharts defaults (`requests.cpu: 75m`, `limits.cpu: 1500m`). Its 24h peak 2m-average CPU is only `~65m`, yet periodic 6-hour Chromium/Turnstile bursts hit CFS period throttling (`rate(container_cpu_cfs_throttled_periods_total[5m])` peak `0.15/s`), tripping `CPUThrottlingHigh` (`pending`).

Relevant repo constraints:
- TrueCharts charts require static hard-coded `mountPath` strings in `persistence`.
- Do not pass `affinity.nodeAffinity` to TrueCharts (`_affinity.tpl` fails with `TODO: not implemented`).
- Preserve `flaresolverr-gluetun` readiness/liveness probes (`vpn-sidecar-health` capability).

## Goals / Non-Goals

**Goals:**
- Stop transient single-scrape `Ready="Unknown"` Flux reconciliation states from entering `pending` in Prometheus while preserving alerting for both explicit failures (`Ready="False"`) and genuinely stuck reconciliations (`Ready="Unknown"`).
- Remove the accidental `truecharts.org/pvc=config` co-location `podAffinity` from `torrents/flaresolverr` with zero PVC risk.
- Give `torrents/flaresolverr` enough CPU burst headroom to eliminate periodic 6-hour `CPUThrottlingHigh` pending spikes while remaining bounded below a 4-core node.

**Non-Goals:**
- Modifying `persistence.config` on the 7 stateful `torrents` deployments (`jellyfin`, `lazy-librarian`, `prowlarr`, `qbittorrent`, `radarr`, `sonarr`, `whisparr`)—renaming persistent volume keys carries PVC recreation/orphan risk and belongs in a dedicated migration plan if pursued.
- Changing `KubeContainerWaiting` (`palworld-daily-restart` intentionally sleeps 5m across two announcement calls before rolling out Palworld; the `1h` alert threshold already handles this).
- Relaxing `NodeSystemSaturation` (`load1 / cores > 2` for `15m`) or `CPUThrottlingHigh` (default `25%` for `15m`) thresholds.
- Remediating `longhorn-system/weekly-nfs-backup-29963520` or the `2026-12-25 16:12 PST` Longhorn `instance-manager` stall on `elite4`/`elite2` (next OpenSpec change).

## Decisions

### 1. Split `flux-health` into `FluxResourceNotReady` (`ready="False"`) and `FluxResourceStuckUnknown` (`count_over_time`)

- **Chosen**:
  - `FluxResourceNotReady`: change `ready!="True"` to `ready="False"`, keep `for: 10m`.
  - `FluxResourceStuckUnknown`:
    ```yaml
    expr: count_over_time(gotk_resource_info{customresource_kind=~"Kustomization|HelmRelease|GitRepository|Bucket|HelmRepository|HelmChart|OCIRepository", ready="Unknown", suspended!="true", type!="oci"}[15m]) >= 20
    for: 5m
    ```
    At the live `30s` `kube-state-metrics` scrape interval, `>= 20` samples represents at least ~10 minutes of `ready="Unknown"` inside a `15m` window. A single-scrape refresh (`1`–`2` samples) never matches the expression, so Prometheus never creates a `pending` alert state. A genuinely stuck reconciliation fires after ~15 minutes total (`10m` accumulated samples + `5m` `for`).
- **Alternatives considered**:
  - *Simply changing `ready!="True"` to `ready="False"`*: Simplest, but loses visibility if a Flux controller wedges and leaves a resource in `Unknown` indefinitely.
  - *Keeping `ready="Unknown"` with `for: 30m`*: Still creates `pending` entries on every single-scrape reconciliation refresh because `for:` only delays `firing`, not `pending`.

### 2. Replace `persistence.config` with `persistence.flaresolverr-config` (`emptyDir`)

- **Chosen**: Set `persistence.config.enabled: false` and add `persistence.flaresolverr-config` with `enabled: true`, `type: emptyDir`, and static `mountPath: /config` in `apps/torrents/flaresolverr/app/helm-release.yaml`.
- **Rationale**: `flaresolverr` uses ephemeral storage (`emptyDir`), so there is zero PVC state to migrate or orphan. Giving the volume a unique key removes the `truecharts.org/pvc=config` label that triggers TrueCharts' cross-app `requiredDuringSchedulingIgnoredDuringExecution` `podAffinity`.
- **Verification note**: If TrueCharts' `flaresolverr` chart still emits a `podAffinity` rule via another default key after disabling `persistence.config`, inspect rendered manifests with `helm template` / live `kubectl get deploy` during apply before committing to any extra override.
- **Alternative considered**: *Overriding `workload.main.podSpec.affinity` directly*: Riskier with TrueCharts deep-merge semantics and `_affinity.tpl` limitations (`nodeAffinity` is unimplemented).

### 3. Raise `flaresolverr` CPU limit to `3000m` and request to `100m`

- **Chosen**: Explicitly configure on `workload.main.podSpec.containers.main.resources`:
  - `requests.cpu: 100m` (up from `75m`, matching its observed `~65m` 2m-average peak)
  - `limits.cpu: 3000m` (up from `1500m`, doubling short CFS burst headroom while staying under the 4-core ceiling of `elite1`–`elite5`)
  - Keep memory unchanged (`requests.memory: 200Mi`, `limits.memory: 2400Mi`) unless chart overrides require restating both CPU and memory fields explicitly.
- **Alternative considered**: *Removing `limits.cpu` entirely*: Completely eliminates CFS throttling alerts, but allows a runaway Chromium tab to consume all 4 cores on a worker node (potentially starving co-located pods or control-plane components).

## Risks / Trade-offs

- **[Risk] TrueCharts `values` merge may keep `truecharts.org/pvc=config` label from another template path** → Mitigation: Verify rendered Deployment YAML (`spec.template.spec.affinity`) after Flux reconciliation or via local `helm template` during apply before closing the task.
- **[Risk] Raising `limits.cpu` to `3000m` may not eliminate all sub-second Chromium throttling if bursts exceed 3 cores** → Mitigation: Monitor `CPUThrottlingHigh` across at least 24h (four 6-hour burst cycles) after apply; if spikes remain, evaluate removing only the `flaresolverr` CPU limit on a dedicated low-load node (`elite3`).
- **[Risk] `count_over_time(...[15m]) >= 20` depends on the `30s` `kube-state-metrics` scrape interval** → Mitigation: Confirmed live scrape interval is `30s`; document the assumption in a YAML comment next to the rule so future scrape-interval changes revisit the threshold.
- **[Risk] `flaresolverr` rollout restarts `flaresolverr-gluetun` sidecar** → Mitigation: Confirm `flaresolverr` pod reaches `2/2 Ready` and retains both Gluetun `readinessProbe` and `livenessProbe` after rollout.

## Migration Plan

1. Update `apps/infrastructure/observability/app/kube-prometheus-stack.helm-release.yaml` and `apps/torrents/flaresolverr/app/helm-release.yaml`.
2. Commit and push to Git; reconcile `observability` and `flaresolverr` Kustomizations via Flux.
3. Verify live PrometheusRule definitions, `flaresolverr` pod affinity/resources/probes, and absence of `FluxResourceNotReady` pending noise and `flaresolverr` `CPUThrottlingHigh` spikes.
4. **Rollback**: Revert the Git commit and reconcile Flux; no PVCs, secrets, or stateful data are modified.
