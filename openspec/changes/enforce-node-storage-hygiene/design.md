# Design

## Context

See `proposal.md` for motivation. Key constraints discovered during the `elite5` incident investigation:
- Longhorn is installed in `longhorn-system` outside FluxCD (`apps/` has no Longhorn HelmRelease).
- K3s node configuration is managed on-host under `/etc/rancher/k3s/config.yaml.d/` (for example, `/etc/rancher/k3s/config.yaml.d/elite.yaml` on `elite5`).
- `apps/kube-system/sysctl-setter.yaml` already demonstrates the repository's pattern for running a privileged `DaemonSet` across all nodes to enforce host-level kernel/sysctls.
- `apps/infrastructure/observability/app/cnpg-alerts.yaml` already defines a `PrometheusRule` (`release: kube-prometheus-stack` label in `observability` namespace) including a `storage.health` group for PVC alerts.

## Goals / Non-Goals

**Goals:**
- Keep GitOps-manageable policies (Prometheus alerts, terminated-pod cleanup `CronJob`, and host `journald` cap enforcement) declarative in `apps/`.
- Document and apply the one-time host/K3s drop-in and Longhorn `Setting` changes that live outside FluxCD.

**Non-Goals:**
- Migrating the entire Longhorn installation into FluxCD in this change.
- Cordoning `elite5` from all workloads (since `elite5` is intentionally part of the 5-node cluster; only `development-workspace` or heavy ephemeral workloads should avoid it if needed later).

## Decisions

1. **Prometheus alerts in `apps/infrastructure/observability/app/node-disk-alerts.yaml`**
   - *Rationale:* Keeping node-level filesystem and `DiskPressure` alerts in a dedicated `PrometheusRule` manifest (with `release: kube-prometheus-stack` label, added to `apps/infrastructure/observability/app/kustomization.yaml`) avoids bloating `kube-prometheus-stack.helm-release.yaml` or mixing node alerts into `cnpg-alerts.yaml`.
   - *Alternative:* Embedding `additionalPrometheusRulesMap` inside `kube-prometheus-stack.helm-release.yaml`; rejected to match the cleaner standalone `PrometheusRule` pattern used by `cnpg-alerts.yaml`.

2. **Terminated-pod sweeper `CronJob` in `apps/kube-system/pod-gc-cronjob.yaml`**
   - *Rationale:* Even with `terminated-pod-gc-threshold=200` on `kube-controller-manager`, an eviction storm can leave 95+ pods on a single node without hitting the global 12,500/200 cap. A lightweight daily `CronJob` (using `bitnami/kubectl` or `alpine/k8s` with a scoped `ClusterRole` granting `get,list,delete` on `pods`) deletes `Failed`/`Succeeded` pods older than 7 days.
   - *Alternative:* Relying solely on `terminated-pod-gc-threshold`; rejected because it only counts total cluster terminated pods, not age.

3. **Host `journald` cap via `sysctl-setter` or host drop-in**
   - *Rationale:* Writing `/etc/systemd/journald.conf.d/size-limit.conf` (`SystemMaxUse=500M`) via a host-mounted `DaemonSet` initContainer (or extending `apps/kube-system/sysctl-setter.yaml` with a `/etc/systemd/journald.conf.d` hostPath mount) ensures new or rebuilt nodes automatically receive the cap.
   - *Alternative:* Manual SSH configuration on `elite1`–`elite5`; works immediately but drifts if a node is re-imaged.

4. **K3s GC/eviction & `elite5` GRUB `pcie_aspm=off` as explicit host tasks**
   - *Rationale:* K3s `/etc/rancher/k3s/config.yaml.d/gc.yaml` and `/etc/default/grub` require service restarts (`k3s` / `k3s-agent`, and host reboot for GRUB), which should not be triggered automatically by a `DaemonSet`.

## Risks / Trade-offs

- **Risk:** Restarting `k3s` / `k3s-agent` on control-plane nodes (`elite1`, `elite2`, `elite5`) simultaneously can disrupt etcd quorum → **Mitigation:** Roll K3s config changes one node at a time, verifying `kubectl get nodes` and etcd health between nodes.
- **Risk:** `pcie_aspm=off` slightly increases idle power draw on `elite5` → **Mitigation:** Acceptable trade-off on a desktop/server node to eliminate continuous `RxErr` log flooding; can be scoped to `nvme_core.default_ps_max_latency_us=0` if preferred.
- **Risk:** `orphan-auto-deletion: "true"` immediately deletes unreferenced replica directories → **Mitigation:** Only delete directories already verified unreferenced by Longhorn; active and detached volumes are unaffected.
