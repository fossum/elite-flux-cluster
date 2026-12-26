# Design

## Context

See [proposal.md](proposal.md) for motivation. Current observability stack (`apps/infrastructure/observability/app/`) already includes:
- `HelmRepository/prometheus-community` (`oci://ghcr.io/prometheus-community/charts`)
- `kube-prometheus-stack` with `remote-node-aware.rules` excluding `up{node!="elite-remote-node1"}`
- `node-exporter` already emitting `node_hwmon_temp_crit_alarm_celsius` and `node_kernel_hung_tasks_total`
- Standalone `PrometheusRule` pattern exemplified by `node-disk-alerts.yaml` (`namespace: observability`, label `release: kube-prometheus-stack`).

All currently reachable nodes (`elite1`, `elite2`, `elite3`, `elite4`, `elite5`) boot and store Longhorn data on **NVMe** SSDs (`/dev/nvme0n1`):
- `elite1`, `elite2`, `elite5`: `WDC PC SN720 SDAPNTW-256G-1006`
- `elite3`: `WD Blue SN580 2TB`
- `elite4`: `Samsung SSD 970 EVO Plus 1TB` (`media_errors: 4,756`, `available_spare: 59%`)
- `/dev/sd*` devices seen on `elite4` are **iSCSI `VIRTUAL-DISK`s** (TrueNAS/Longhorn), not physical SATA drives.

## Goals / Non-Goals

**Goals:**
- Detect SMART/NVMe degradation early (before timeouts/data loss) with minimal operational overhead.
- Reuse existing `HelmRepository/prometheus-community` and `remote-node-aware.rules` conventions.
- Alert on existing `node-exporter` critical thermal alarms and kernel hung tasks with zero new exporters.

**Non-Goals:**
- Host `journald` scraping in Promtail or enabling Loki Ruler for PCIe `AER:` log patterns (Option 3 — intentionally deferred).
- Replacing `elite4`'s failing SSD (handled as hardware maintenance after `kubectl drain elite4`).
- Modifying existing `node-disk-alerts.yaml` rules.

## Decisions

### 1. Deploy `prometheus-smartctl-exporter` `0.20.1` via Flux `HelmRelease`

- **Chosen**: `apps/infrastructure/observability/app/smartctl-exporter.helm-release.yaml` referencing `HelmRepository/prometheus-community` (`oci://ghcr.io/prometheus-community/charts`, already exists).
- **Device filtering**: Configure `common.config` / `extraArgs` to scan NVMe physical devices (`--smartctl.scan-device-type=nvme` or `config.device_include: ^/dev/nvme.*`), excluding iSCSI `/dev/sd*` virtual disks that fail SMART queries. Verify exact config schema against chart `0.20.1` via `helm template` before deploying.
- **Scraping & `elite-remote-node1` awareness**:
  - `serviceMonitor.enabled: true`, `extraLabels: {release: kube-prometheus-stack}`, `interval: 60s`, `scrapeTimeout: 30s`, `attachMetadata: {node: true}`.
  - Note: Confirm `kube-prometheus-stack` `remote-node-aware.rules` `TargetDown` matches `node="elite-remote-node1"` when `smartctl-exporter` runs on all nodes (`tolerations: [{effect: NoSchedule, operator: Exists}]`).
- **Resources**: Small footprint matching `promtail`/`blackbox-exporter` conventions (`requests: {cpu: 20m, memory: 32Mi}`, `limits: {cpu: 100m, memory: 64Mi}`).
- **Rules**: Enable chart's built-in `prometheusRules` (`extraLabels: {release: kube-prometheus-stack}`) **and** put our custom `SmartCTLDeviceAvailableSpareLow` (`smartctl_device_available_spare < 80`, `for: 15m`, `warning`) in `node-hardware-alerts.yaml` (so custom rules stay cleanly version-controlled alongside `NodeHardwareTempCritical` and `NodeKernelHungTasks`).

### 2. Zero-exporter `node-exporter` rules in `node-hardware-alerts.yaml`

- **Chosen**: Create `apps/infrastructure/observability/app/node-hardware-alerts.yaml` mirroring `node-disk-alerts.yaml`:
  - `SmartCTLDeviceAvailableSpareLow`: `smartctl_device_available_spare < 80` (`for: 15m`, `severity: warning`)
  - `NodeHardwareTempCritical`: `node_hwmon_temp_crit_alarm_celsius > 0` (`for: 5m`, `severity: critical`)
  - `NodeKernelHungTasks`: `increase(node_kernel_hung_tasks_total[10m]) > 0` (`for: 2m`, `severity: warning`)
- **Alternative considered**: *Embedding these in `kube-prometheus-stack.helm-release.yaml`*: Avoided because standalone `PrometheusRule` files (`node-disk-alerts.yaml`, `cnpg-alerts.yaml`) are the repo's established pattern and avoid triggering a full Prometheus HelmRelease upgrade just to edit a rule.

## Risks / Trade-offs

- **[Risk] `smartctl_device_media_errors != 0` will immediately fire `critical` on `elite4`** → Mitigation: Expected! Confirms end-to-end detection works. Note that `elite4` is already cordoned and evacuated; alert clears once the failing SSD is replaced.
- **[Risk] Chart `0.20.1` `extraArgs` / `config.device_include` format or privileged container access on K3s** → Mitigation: Dry-run with `helm template` during apply and verify pod logs + `/metrics` across `elite1`–`elite5` (checking zero errors against `/dev/sd*` iSCSI disks).
- **[Risk] If a future node uses a physical SATA SSD (`/dev/sda`) instead of NVMe, `nvme`-only scan would skip it** → Mitigation: Document in a YAML comment in `smartctl-exporter.helm-release.yaml` (can switch to `device_exclude` matching iSCSI virtual disks if SATA hardware is ever added).
- **[Risk] `TargetDown` could fire when `elite-remote-node1` is offline if `up` lacks `node` label** → Mitigation: `attachMetadata.node: true` attaches the Kubernetes node name, and we'll verify `up{job=~".*smartctl.*"}` labels during apply.

## Migration Plan

1. Add `smartctl-exporter.helm-release.yaml` and `node-hardware-alerts.yaml`, register both in `apps/infrastructure/observability/app/kustomization.yaml`.
2. Validate with `kustomize build` and `helm template` (`smartctl-exporter` `0.20.1`).
3. Commit, push, reconcile `observability` Kustomization and `helmrelease/smartctl-exporter`.
4. Verify `smartctl_device_*` metrics on all 5 Ready nodes, zero `/dev/sd*` errors in exporter logs, and confirm `elite4` triggers `SmartCTLDeviceMediaErrors` (`critical`) + `SmartCTLDeviceAvailableSpareLow` (`warning`) while `elite1`, `elite2`, `elite3`, `elite5` stay healthy.
5. **Rollback**: Remove the 2 entries from `kustomization.yaml`, commit/push, and reconcile Flux (read-only exporter, no stateful data).
