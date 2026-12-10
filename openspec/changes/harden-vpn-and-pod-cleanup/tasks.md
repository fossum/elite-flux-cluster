# Tasks

## 1. Gluetun VPN Health Probes (`torrents`)

- [x] 1.1 Verify whether TrueCharts `addons.gluetun.container.probes` passes `livenessProbe`/`readinessProbe` to the rendered `Deployment` (via `helm template` or `kubectl get deploy -n torrents flaresolverr -o yaml`), and verify `/gluetun-entrypoint healthcheck` succeeds inside a running `*-gluetun` container
- [x] 1.2 Add `livenessProbe` and `readinessProbe` (`/gluetun-entrypoint healthcheck`, `initialDelaySeconds: 90`, `periodSeconds: 30`, `timeoutSeconds: 10`, readiness `failureThreshold: 3`, liveness `failureThreshold: 5`) to `apps/torrents/vpn-config.secret.yaml` (decrypting and re-encrypting with SOPS) or via `postRenderers` in `apps/torrents/{flaresolverr,prowlarr,qbittorrent,transmission}/app/helm-release.yaml` if `addons.gluetun` omits `probes`
- [x] 1.3 Reconcile Flux in `torrents` and verify all four `*-gluetun` containers (`flaresolverr`, `prowlarr`, `qbittorrent`, `transmission`) show active `livenessProbe` and `readinessProbe` definitions and remain `Ready`

## 2. Cluster-Wide Stale Pod Reaper (`kube-system`)

- [x] 2.1 Update `apps/kube-system/pod-gc-cronjob.yaml` to run every 6 hours (`0 */6 * * *`), lower the retention window from 7 days (`604800`s) to 24 hours (`86400`s), and include `Unknown` phase pods alongside `Failed` and `Succeeded`
- [x] 2.2 Validate the Kustomize build locally (`kubectl kustomize apps/kube-system`), reconcile Flux, and trigger a manual `kubectl create job --from=cronjob/pod-gc` run to verify stale pods are deleted while `Running` and `Pending` pods remain untouched
