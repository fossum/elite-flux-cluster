# Proposal

## Why

Gluetun VPN sidecars in the `torrents` namespace (`flaresolverr`, `prowlarr`, `qbittorrent`, `transmission`) currently run without Kubernetes `livenessProbe` or `readinessProbe` definitions, allowing stalled VPN tunnels (such as `flaresolverr-gluetun` losing outbound connectivity for 8 days) to remain marked `Running` and `Ready` indefinitely. In addition, terminated pods (`Evicted`, `Error`, `ContainerStatusUnknown`, `Completed`) accumulate across namespaces because Kubernetes' default `terminated-pod-gc-threshold` (`12500`) is never reached in this cluster.

## What Changes

- Add Kubernetes `livenessProbe` and `readinessProbe` checks to all `*-gluetun` VPN sidecar containers in `torrents` via the shared `vpn-addon-config` (`apps/torrents/vpn-config.secret.yaml`) or `HelmRelease` `postRenderers` if the TrueCharts `addons.gluetun` schema does not pass `probes` through.
- Deploy a GitOps-managed `CronJob` pod reaper (with a scoped `ServiceAccount`, `ClusterRole`, and `ClusterRoleBinding`) to periodically delete `Failed` (`Evicted`, `Error`, `ContainerStatusUnknown`) and old `Succeeded` (`Completed`) pods past a retention window (e.g., 24h) across all namespaces.

## Capabilities

### New Capabilities
- `vpn-sidecar-health`: Health probing (`livenessProbe` and `readinessProbe`) for Gluetun VPN sidecars so pods with dead VPN tunnels are pulled from Service endpoints and restarted automatically.
- `stale-pod-reaper`: Automated periodic garbage collection of terminated, evicted, and `ContainerStatusUnknown` pods across cluster namespaces past a configurable age threshold.

### Modified Capabilities

## Impact

- `apps/torrents/vpn-config.secret.yaml` (SOPS-encrypted `vpn-addon-config` `ConfigMap`) and/or `HelmRelease` manifests in `apps/torrents/{flaresolverr,prowlarr,qbittorrent,transmission}/app/helm-release.yaml`.
- New cluster maintenance manifests under `apps/kube-system/` (or `apps/system/`) for the pod-reaper `CronJob` and RBAC resources, wired into Kustomize.
