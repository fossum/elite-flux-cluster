# Spec Delta

## Purpose

Provides proactive Prometheus alerting for physical storage SMART/NVMe degradation, hardware thermal critical alarms, and kernel hung tasks across all cluster nodes so failing hardware is detected before it triggers storage outages.

## ADDED Requirements

### Requirement: Physical storage SMART metrics are collected on every Ready node
The observability stack SHALL run `prometheus-smartctl-exporter` as a DaemonSet in `observability` targeting physical NVMe/block devices (excluding iSCSI virtual disks) and scrape it via a `ServiceMonitor` carrying node metadata.

#### Scenario: Exporter scrapes NVMe health across healthy nodes
- **WHEN** `smartctl-exporter` is running on `elite1`, `elite2`, `elite3`, `elite4`, and `elite5`
- **THEN** Prometheus scrapes `smartctl_device_*` metrics for each physical NVMe drive without polling iSCSI virtual disks (`/dev/sd*`)

#### Scenario: Offline remote node does not trigger TargetDown
- **WHEN** `elite-remote-node1` is powered down (`NotReady`)
- **THEN** `TargetDown` does not fire for `smartctl-exporter` because `ServiceMonitor` node metadata enables the existing `remote-node-aware.rules` exclusion

### Requirement: SMART media errors, controller warnings, and bad status trigger critical alerts
Prometheus SHALL fire `critical` alerts when any monitored drive reports non-zero `smartctl_device_media_errors`, non-zero `smartctl_device_critical_warning`, or `smartctl_device_smart_status != 1`.

#### Scenario: Failing NVMe drive reports media errors
- **WHEN** `smartctl_device_media_errors` is greater than `0` for `1m` on a node
- **THEN** Alertmanager receives `SmartCTLDeviceMediaErrors` (`severity="critical"`) identifying the affected device and node/instance

### Requirement: Early available-spare depletion triggers a warning alert
Prometheus SHALL fire a `warning` alert when `smartctl_device_available_spare` drops below `80` percent for `15m`, well ahead of typical vendor `10%` thresholds, while also keeping the threshold breach alert enabled.

#### Scenario: Drive burns through spare blocks before vendor threshold
- **WHEN** a drive reports `smartctl_device_available_spare < 80` for `15m`
- **THEN** Alertmanager receives `SmartCTLDeviceAvailableSpareLow` (`severity="warning"`) identifying the affected device and node/instance

### Requirement: Hardware thermal alarms and kernel hung tasks trigger alerts
Prometheus SHALL evaluate alerts on existing `node-exporter` metrics `node_hwmon_temp_crit_alarm_celsius` (`> 0` for `5m`, `critical`) and `node_kernel_hung_tasks_total` (`increase(...[10m]) > 0` for `2m`, `warning`).

#### Scenario: Thermal sensor asserts critical alarm
- **WHEN** `node_hwmon_temp_crit_alarm_celsius` is greater than `0` for `5m`
- **THEN** Alertmanager receives `NodeHardwareTempCritical` (`severity="critical"`) identifying the affected instance and sensor

#### Scenario: Kernel detects a hung task
- **WHEN** `increase(node_kernel_hung_tasks_total[10m])` is greater than `0` for `2m`
- **THEN** Alertmanager receives `NodeKernelHungTasks` (`severity="warning"`) identifying the affected instance
