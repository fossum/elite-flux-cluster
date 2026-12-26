# Tasks

## 1. Author Manifests

- [x] 1.1 Create `apps/infrastructure/observability/app/smartctl-exporter.helm-release.yaml` deploying `prometheus-smartctl-exporter` `0.20.1` from `HelmRepository/prometheus-community` in `observability`, configured to monitor NVMe devices only (documenting the iSCSI `/dev/sd*` exclusion reason), with `ServiceMonitor` (`release: kube-prometheus-stack`, `attachMetadata.node: true`), built-in `prometheusRules` enabled (`release: kube-prometheus-stack`), and bounded resources. Verify YAML syntax and `helm template` output.
- [x] 1.2 Create `apps/infrastructure/observability/app/node-hardware-alerts.yaml` (`PrometheusRule` in `observability`, label `release: kube-prometheus-stack`) defining `SmartCTLDeviceAvailableSpareLow` (`< 80`, `for: 15m`, `warning`), `NodeHardwareTempCritical` (`node_hwmon_temp_crit_alarm_celsius > 0`, `for: 5m`, `critical`), and `NodeKernelHungTasks` (`increase(node_kernel_hung_tasks_total[10m]) > 0`, `for: 2m`, `warning`). Verify YAML syntax.
- [x] 1.3 Register `smartctl-exporter.helm-release.yaml` and `node-hardware-alerts.yaml` in `apps/infrastructure/observability/app/kustomization.yaml` and verify `kubectl kustomize apps/infrastructure/observability/app` succeeds cleanly.

## 2. Deploy & Verify Live

- [ ] 2.1 Commit, push, and reconcile `observability` Kustomization and `helmrelease/smartctl-exporter`. Verify `smartctl-exporter` DaemonSet pods are `Running` on all 5 Ready nodes (`elite1`–`elite5`) with zero iSCSI `/dev/sd*` scan errors in logs.
- [ ] 2.2 Verify Prometheus scrapes `smartctl_device_*` metrics for all 5 NVMe drives (with `node` metadata label attached) and loads all expected `PrometheusRule` alerts (`SmartCTLDeviceMediaErrors`, `SmartCTLDeviceCriticalWarning`, `SmartCTLDeviceStatus`, `SmartCTLDeviceAvailableSpareLow`, `NodeHardwareTempCritical`, `NodeKernelHungTasks`). Confirm `elite4` fires `SmartCTLDeviceMediaErrors` (`critical`) and `SmartCTLDeviceAvailableSpareLow` (`warning`) while `elite1`, `elite2`, `elite3`, and `elite5` remain clean.

## Workflow follow-up

- Replace `elite4`'s failing Samsung 970 EVO Plus and verify both `SmartCTLDeviceMediaErrors` and `SmartCTLDeviceAvailableSpareLow` auto-resolve afterward.
- Archive `add-node-hardware-alerting` after live verification passes (`openspec archive add-node-hardware-alerting`).
