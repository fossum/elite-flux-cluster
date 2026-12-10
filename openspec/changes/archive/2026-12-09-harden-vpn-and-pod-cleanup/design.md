# Design

## Context

See `proposal.md` for motivation. Currently:
- Four `HelmRelease`s in `apps/torrents/` (`flaresolverr`, `prowlarr`, `qbittorrent`, `transmission`) import `addons.yaml` from the SOPS-encrypted `vpn-addon-config` `ConfigMap` (`apps/torrents/vpn-config.secret.yaml`), which configures `qmcgaw/gluetun:latest` with `HEALTH_VPN_DURATION_INITIAL: 90s` and no Kubernetes `livenessProbe` or `readinessProbe`.
- The cluster runs K3s across `elite1`–`elite5` and `elite-remote-node1`, where terminated/evicted pods remain in etcd until the default `kube-controller-manager` threshold of `12500` is reached.

## Goals / Non-Goals

**Goals:**
- Detect stalled or disconnected Gluetun VPN tunnels automatically via Kubernetes probes on all `*-gluetun` sidecars.
- Continuously reap stale `Failed`, `Evicted`, `ContainerStatusUnknown`, and old `Completed` pods across all namespaces via a GitOps-managed `CronJob`.

**Non-Goals:**
- Switching PIA from OpenVPN to WireGuard (can be evaluated separately if OpenVPN reconnects remain noisy).
- Modifying host-level K3s `kube-controller-manager` flags outside GitOps.
- Solving the underlying node storage/memory pressure causing `development-workspace` evictions (tracked separately in `enforce-node-storage-hygiene`).

## Decisions

1. **Gluetun probe mechanism: `/gluetun-entrypoint healthcheck` exec probe**
   - *Choice*: Use `exec: { command: ["/gluetun-entrypoint", "healthcheck"] }` (or Gluetun's built-in HTTP healthcheck server if enabled) with `initialDelaySeconds: 90` (matching `HEALTH_VPN_DURATION_INITIAL`), `periodSeconds: 30`, `timeoutSeconds: 10`, `failureThreshold: 3` (readiness) / `failureThreshold: 5` (liveness).
   - *Rationale*: `/gluetun-entrypoint healthcheck` is built into `qmcgaw/gluetun` and verifies actual VPN tunnel connectivity, not just process aliveness.
   - *Alternative*: Adding `HEALTH_SERVER_ADDRESS` and using `httpGet`. Exec probe avoids opening an extra port or changing firewall rules.

2. **Where to inject Gluetun probes: `vpn-addon-config` first, `HelmRelease` `postRenderers` fallback**
   - *Choice*: Test whether TrueCharts' `addons.gluetun.container.probes` passes `livenessProbe`/`readinessProbe` through to the rendered `Deployment`. If the TrueCharts common library ignores `probes` on the `gluetun` addon container, apply a Kustomize `postRenderers` strategic-merge/JSON patch on the four `HelmRelease`s.
   - *Rationale*: Configuring in `apps/torrents/vpn-config.secret.yaml` keeps a single source of truth; `postRenderers` is a clean Flux-native fallback if the chart schema omits it.

3. **Pod reaper implementation: Update existing `apps/kube-system/pod-gc-cronjob.yaml`**
   - *Choice*: Update the existing `pod-gc` `CronJob` in `apps/kube-system/pod-gc-cronjob.yaml` (`alpine/k8s:1.32.4`, existing `ServiceAccount`/`ClusterRole`/`ClusterRoleBinding`) to run every 6 hours (`0 */6 * * *`), lower the retention cutoff from 7 days (`604800`s) to 24 hours (`86400`s), and include `Unknown` phase alongside `Failed` and `Succeeded`.
   - *Rationale*: Reuses the existing GitOps `pod-gc` `CronJob` instead of creating a duplicate reaper, handles `ContainerStatusUnknown`/`Unknown` pods as well as `Evicted`/`Error`/`Completed`, and avoids host-level K3s config drift.
   - *Alternative*: Lowering `--terminated-pod-gc-threshold` on K3s control-plane nodes. Rejected because it requires manual host changes outside GitOps.

## Risks / Trade-offs

- **Aggressive liveness probe causing crash loops during PIA outages** → Mitigate with `initialDelaySeconds: 90`, `periodSeconds: 30`, and `failureThreshold: 5` (2.5 minutes of consecutive failures before restart).
- **Deleting a failed pod before debugging** → Mitigate with a 24-hour age retention filter so recent failures remain inspectable.
- **SOPS secret editing risk on `vpn-config.secret.yaml`** → Decrypt, edit, and re-encrypt using SOPS before committing; never commit plaintext secrets.
