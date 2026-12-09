# Proposal

## Why

On December 5, 2026, `elite5` (`192.168.1.55`) experienced a `DiskPressure` outage that evicted running workloads and triggered a cascading eviction storm of rescheduled pods. Post-incident investigation revealed multiple systemic storage gaps across the cluster: `497.28 GiB` of unreferenced Longhorn orphan replicas accumulated because `orphan-auto-deletion` was disabled, unbounded `systemd-journald` and NVMe PCIe `RxErr` log spam consumed gigabytes on `/`, terminated pods lingered indefinitely, and no Prometheus alerts warned before `/` approached eviction thresholds.

## What Changes

- Enable Longhorn `orphan-auto-deletion` (`"true"`) in `longhorn-system` while keeping existing disk-reservation thresholds (`storage-minimal-available-percentage: "25"`, `storage-reserved-percentage-for-default-disk: "30"`).
- Enforce host-level log hygiene across `elite1`–`elite5`: cap `systemd-journald` to `500M` via `/etc/systemd/journald.conf.d/size-limit.conf` and suppress NVMe PCIe AER `RxErr` log flooding on `elite5` via kernel boot parameters.
- Enforce K3s/Kubelet garbage collection and eviction guardrails across `elite1`–`elite5` (image GC thresholds, container log rotation, soft/hard eviction thresholds, and `terminated-pod-gc-threshold=200`), plus a GitOps-managed daily `CronJob` in `kube-system` to prune stale `Failed`/`Succeeded` pods.
- Add proactive node disk and `DiskPressure` Prometheus alert rules in `observability` (`apps/infrastructure/observability/app/`).

## Capabilities

### New Capabilities
- `node-storage-hygiene`: Host OS journald size caps, NVMe PCIe AER log-spam suppression, K3s/Kubelet image/eviction/log-rotation thresholds, and automated terminated-pod pruning.
- `longhorn-orphan-cleanup`: Automatic reclamation of unreferenced Longhorn replica directories on `/mnt/kubernetes-data` without affecting active or detached volumes.
- `node-disk-alerting`: Prometheus alerting rules for node `/` and `/mnt/kubernetes-data` utilization thresholds and `DiskPressure` conditions.

### Modified Capabilities

## Impact

- **Cluster Storage (`longhorn-system`)**: `settings.longhorn.io/orphan-auto-deletion` updated to `"true"`.
- **GitOps Manifests (`apps/kube-system/`, `apps/infrastructure/observability/app/`)**: New terminated-pod cleanup `CronJob`, extended host-tuning `DaemonSet` (or companion host-config script), and new `PrometheusRule` alerts.
- **Host & K3s Configuration (`elite1`–`elite5`)**: `/etc/systemd/journald.conf.d/size-limit.conf`, `/etc/rancher/k3s/config.yaml.d/` GC/eviction drops-ins, and `/etc/default/grub` (`pcie_aspm=off` on `elite5`).
