# Tasks

## 1. Longhorn Orphan Auto-Deletion

- [x] 1.1 Patch `settings.longhorn.io/orphan-auto-deletion` in `longhorn-system` to `"true"` and verify `kubectl get settings.longhorn.io -n longhorn-system orphan-auto-deletion -o jsonpath='{.value}'` returns `"true"` alongside `storage-minimal-available-percentage=25` and `storage-reserved-percentage-for-default-disk=30`.

## 2. Proactive Node Disk Alerting (GitOps)

- [x] 2.1 Create `apps/infrastructure/observability/app/node-disk-alerts.yaml` defining a `PrometheusRule` (`release: kube-prometheus-stack`) with warning (`>75%` for `15m`) and critical (`>85%` for `5m`) alerts on `/` and `/mnt/kubernetes-data`, plus a critical `DiskPressure` alert (`>0` for `2m`), and add it to `apps/infrastructure/observability/app/kustomization.yaml`.
- [ ] 2.2 Validate the manifests with `kubectl kustomize apps/infrastructure/observability/app` and, after Flux reconciliation, verify the rule group appears in Prometheus via `.agents/skills/prometheus/scripts/prom_tool.py query 'ALERTS'`.

## 3. Terminated Pod Sweeper & Host Journald Cap (GitOps)

- [x] 3.1 Create `apps/kube-system/pod-gc-cronjob.yaml` with a daily `CronJob`, `ServiceAccount`, `ClusterRole`, and `ClusterRoleBinding` that deletes `Failed`/`Succeeded` pods older than 7 days, add it to `apps/kube-system/kustomization.yaml`, and verify with `kubectl kustomize apps/kube-system`.
- [ ] 3.2 Extend `apps/kube-system/sysctl-setter.yaml` (or add a companion init step) to enforce `/etc/systemd/journald.conf.d/size-limit.conf` (`SystemMaxUse=500M`) across all nodes, and verify `journalctl --disk-usage` on `elite1`–`elite5` stays `<= 500M` after `systemd-journald` reload/restart.

## 4. K3s GC/Eviction Thresholds & NVMe AER Mitigation (Host Config)

- [ ] 4.1 Roll out `/etc/rancher/k3s/config.yaml.d/gc.yaml` across `elite1`–`elite5` one node at a time (setting `image-gc-high-threshold=75`, `image-gc-low-threshold=65`, `container-log-max-size=50Mi`, `container-log-max-files=3`, `eviction-hard`, `eviction-soft`, and `terminated-pod-gc-threshold=200` on server nodes), verifying `kubectl get nodes` stays `Ready` after each node restart.
- [ ] 4.2 Add `pcie_aspm=off` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub` on `elite5`, run `update-grub`, reboot `elite5`, and verify `dmesg` no longer logs continuous `PCIe Bus Error: severity=Correctable ... RxErr` entries.
