# Proposal

## Why

The cluster currently has **no hardware-failure alerting**: `elite4`'s failing Samsung 970 EVO Plus 1TB (`available_spare: 59%`, `media_errors: 4,756`, `num_err_log_entries: 4,754`, `4,690` PCIe AER errors/10m) was only discovered manually via SSH after causing a Longhorn replica timeout storm. Adding SMART/NVMe telemetry alongside alerts on existing `node-exporter` thermal and hung-task metrics gives proactive visibility before hardware degrades into storage outages.

## What Changes

- **Deploy `prometheus-smartctl-exporter` via FluxCD** in `observability` (reusing existing `HelmRepository/prometheus-community`):
  - Add `apps/infrastructure/observability/app/smartctl-exporter.helm-release.yaml` using `prometheus-smartctl-exporter` chart `0.20.1` (`appVersion: v0.15.0`).
  - Configure `ServiceMonitor` (`release: kube-prometheus-stack`, `attachMetadata.node: true` so `remote-node-aware.rules` cleanly ignores offline `elite-remote-node1`), bounded CPU/memory resources, and NVMe/physical-disk filtering (excluding iSCSI virtual disks).
  - Enable SMART alerting rules covering:
    - `SmartCTLDeviceMediaErrors` (`smartctl_device_media_errors != 0`, `critical`)
    - `SmartCTLDeviceCriticalWarning` (`smartctl_device_critical_warning != 0`, `critical`)
    - `SmartCTLDeviceStatus` (`smartctl_device_smart_status != 1`, `critical`)
    - `SmartCTLDeviceAvailableSpareLow` *(custom early-warning rule)* (`smartctl_device_available_spare < 80`, `for: 15m`, `warning` — catches drives like `elite4` at `59%` well before the vendor `10%` threshold!)
    - `SmartCTLDeviceAvailableSpareUnderThreshold` (`warning`), `SmartCTLDDeviceTemperature` (`> 60°C`, `warning`), and `SmartCTLDInterfaceSlow` (`warning`).
- **Add zero-exporter `node-exporter` hardware rules** in `apps/infrastructure/observability/app/node-hardware-alerts.yaml` (matching `node-disk-alerts.yaml` conventions):
  - `NodeHardwareTempCritical` (`node_hwmon_temp_crit_alarm_celsius > 0`, `for: 5m`, `critical`)
  - `NodeKernelHungTasks` (`increase(node_kernel_hung_tasks_total[10m]) > 0`, `for: 2m`, `warning`)
- **Register both manifests** in `apps/infrastructure/observability/app/kustomization.yaml`.

## Capabilities

### New Capabilities

- `node-hardware-alerting`: Collects SMART/NVMe device health metrics from every node and evaluates Prometheus alerts for media errors, controller warnings, failing SMART status, early available-spare depletion, overheating, degraded interface speed, hardware critical thermal alarms, and kernel hung tasks.

### Modified Capabilities

<!-- None. Existing node-disk-alerting requirements remain unchanged. -->

## Impact

- **New / modified manifests**:
  - `apps/infrastructure/observability/app/smartctl-exporter.helm-release.yaml`
  - `apps/infrastructure/observability/app/node-hardware-alerts.yaml`
  - `apps/infrastructure/observability/app/kustomization.yaml`
- **Cluster behavior**:
  - Adds one lightweight `smartctl-exporter` DaemonSet pod per Ready node (privileged read-only block-device access required by `smartctl`).
  - Once deployed, `elite4` will **immediately fire** `SmartCTLDeviceMediaErrors` (`critical`) and `SmartCTLDeviceAvailableSpareLow` (`warning`) — confirming end-to-end alerting until `elite4`'s failing SSD is replaced!
- **No breaking changes** to existing workloads, storage, or Alertmanager routing.
