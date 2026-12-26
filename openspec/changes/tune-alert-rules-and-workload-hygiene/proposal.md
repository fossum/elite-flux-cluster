# Proposal

## Why

Analysis of Prometheus alerts on `2026-12-25` showed that while only one actionable alert is firing (`longhorn-system/weekly-nfs-backup-29963520`), the cluster generates high volumes of avoidable pending-alert noise and unnecessary node saturation:

- `FluxResourceNotReady` produced **40 single-scrape `pending` events across 18 Kustomizations** today because `ready!="True"` matches transient `Ready="Unknown"` states during normal reconciliation.
- `torrents/flaresolverr` hit `CPUThrottlingHigh` (`pending`) roughly every **6 hours** with TrueCharts default container resources (`requests.cpu: 75m`, `limits.cpu: 1500m`).
- **8 of 9 pods in `torrents`**—including stateless `flaresolverr` (`type: emptyDir`)—are hard-pinned onto `elite1` (44 pods, 10x `NodeSystemSaturation` spikes in 24h vs. `elite3` with 17 pods at 14% CPU) via TrueCharts' auto-generated `podAffinity` on `truecharts.org/pvc=config`.

Fixing alert signal-to-noise and low-risk workload hygiene first gives us a clean baseline before tackling the two real failures (`weekly-nfs-backup` `BackoffLimitExceeded` and the `16:12 PST` Longhorn `instance-manager` CPU/IO stall on `elite4`/`elite2`) in a follow-up change.

## What Changes

- **Tune Flux health alerting** in `apps/infrastructure/observability/app/kube-prometheus-stack.helm-release.yaml`:
  - Restrict `FluxResourceNotReady` to `ready="False"` (keeping `for: 10m`) so transient single-scrape `Ready="Unknown"` reconciliation states no longer create `pending` alert churn.
  - Add `FluxResourceStuckUnknown` using a time-window query (`count_over_time(...{ready="Unknown"}[15m]) >= 10` or equivalent Prometheus range check verified against the scrape interval) so genuinely stalled reconciliations still alert as `warning` without firing `pending` on momentary refreshes.
- **Right-size `flaresolverr` CPU resources and remove unintended node co-location** in `apps/torrents/flaresolverr/app/helm-release.yaml`:
  - Disable the generic `persistence.config` key (currently `emptyDir`) and replace it with a uniquely named `emptyDir` volume mounted at static path `/config` so TrueCharts no longer attaches the `truecharts.org/pvc=config` `podAffinity` that pins `flaresolverr` to `elite1`.
  - Set explicit CPU resources on the `flaresolverr` `main` container (raising `requests.cpu` and relaxing/raising `limits.cpu` above the `1500m` burst ceiling) to eliminate periodic 6-hour `CPUThrottlingHigh` pending spikes while leaving the `*-gluetun` VPN sidecar probes untouched.
- **Document deferred items (no changes in this change)**:
  - Keep `KubeContainerWaiting` unchanged (`palworld-daily-restart` has an intentional 5m announcement init wait, far below the `1h` threshold).
  - Keep `NodeSystemSaturation` threshold unchanged (`load1 / cores > 2` for `15m`) so real node contention stays visible.
  - Keep `persistence.config` untouched on the 7 stateful `torrents` apps (`jellyfin`, `lazy-librarian`, `prowlarr`, `qbittorrent`, `radarr`, `sonarr`, `whisparr`) to avoid PVC recreation/orphaning; evaluate safe rebalancing separately.
  - Defer the two real failures (`weekly-nfs-backup-29963520` and the `16:12 PST` Longhorn `instance-manager` stall on `elite4`/`elite2`) to the next OpenSpec change.

## Capabilities

### New Capabilities

- `flux-health-alerting`: Governs Prometheus alerting semantics for FluxCD resource readiness so transient `Ready="Unknown"` reconciliations do not generate alert noise while failed (`Ready="False"`) or persistently stalled (`Ready="Unknown"`) resources still alert.
- `workload-scheduling-hygiene`: Governs decoupling stateless/ephemeral `torrents` workloads from unintended TrueCharts `truecharts.org/pvc=config` co-location affinity and right-sizing CPU limits/requests to prevent periodic throttling alerts.

### Modified Capabilities

<!-- None. Existing node-disk-alerting and vpn-sidecar-health requirements are unchanged. -->

## Impact

- **Modified manifests**:
  - `apps/infrastructure/observability/app/kube-prometheus-stack.helm-release.yaml` (`flux-health` rule group)
  - `apps/torrents/flaresolverr/app/helm-release.yaml` (`workload.main.podSpec.containers.main.resources` and `persistence`)
- **Runtime effects**:
  - Prometheus reloads `kube-prometheus-stack-flux-health` rules with no pod restart required.
  - `torrents/flaresolverr` rolls out once, may reschedule off `elite1` onto a less-loaded node, and keeps its `flaresolverr-gluetun` VPN sidecar probes intact per `vpn-sidecar-health`.
- **No breaking changes** to PVCs, ingresses, or Alertmanager routing secrets.
