# Tasks

## 1. Flux Health Alert Rules

- [x] 1.1 Update `additionalPrometheusRulesMap.flux-health` in `apps/infrastructure/observability/app/kube-prometheus-stack.helm-release.yaml`: restrict `FluxResourceNotReady` to `ready="False"` (`for: 10m`) and add `FluxResourceStuckUnknown` using `count_over_time(gotk_resource_info{..., ready="Unknown", suspended!="true", type!="oci"}[15m]) >= 20` with `for: 5m` (documenting the `30s` `kube-state-metrics` scrape interval assumption in a YAML comment). Verify YAML syntax and `kustomize build apps/infrastructure/observability/app` succeeds cleanly.
- [x] 1.2 Reconcile the `observability` Kustomization and `kube-prometheus-stack` HelmRelease via Flux (`flux reconcile kustomization observability -n flux-system --with-source` and wait for `Ready=True`), then verify via `.agents/skills/prometheus/scripts/prom_tool.py` / Prometheus `/api/v1/rules` that both `FluxResourceNotReady` and `FluxResourceStuckUnknown` are loaded with the expected expressions and `state=inactive`.

## 2. Flaresolverr Scheduling & CPU Hygiene

- [x] 2.1 Update `apps/torrents/flaresolverr/app/helm-release.yaml`: disable `persistence.config` (`enabled: false`), add `persistence.flaresolverr-config` (`enabled: true`, `type: emptyDir`, static `mountPath: /config`), and set `workload.main.podSpec.containers.main.resources` to `requests.cpu: 100m`, `requests.memory: 200Mi`, `limits.cpu: 3000m`, `limits.memory: 2400Mi`. Verify YAML syntax and `kustomize build apps/torrents/flaresolverr/app` succeeds cleanly.
- [x] 2.2 Render or reconcile `torrents/flaresolverr` and inspect `kubectl get deploy -n torrents flaresolverr -o yaml` to verify: (a) no `requiredDuringSchedulingIgnoredDuringExecution` rule matches `truecharts.org/pvc=config`, (b) an `emptyDir` volume is mounted at `/config`, (c) `flaresolverr` container has `requests.cpu=100m` and `limits.cpu=3000m`, (d) `flaresolverr-gluetun` keeps both readiness and liveness probes, and (e) the pod reaches `2/2 Ready`.

## 3. End-to-End Verification

- [ ] 3.1 Confirm Flux reconciles `observability` and `flaresolverr` with zero new errors, check Prometheus `ALERTS` history after reconciliation to verify transient `ready="Unknown"` `FluxResourceNotReady` pending blips stop occurring, and record `flaresolverr`'s scheduled node and `CPUThrottlingHigh` status over a subsequent 6-hour burst window (and confirm `weekly-nfs-backup-29963520` remains the only pre-existing firing alert until the follow-up failure-remediation change).

## Workflow follow-up

- Archive the change once implementation and verification tasks are complete (`openspec archive tune-alert-rules-and-workload-hygiene`).
- Open the next OpenSpec change to investigate and remediate the two deferred real failures: `longhorn-system/weekly-nfs-backup-29963520` (`BackoffLimitExceeded`) and the `2026-12-25 16:12 PST` Longhorn `instance-manager` CPU/IO stall on `elite4`/`elite2`.
