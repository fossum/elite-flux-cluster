# Tasks

## 1. Retrofit Shared Local Chart and Batch 1 (Low-Risk Workloads)

- [x] 1.1 Override `persistence.{tmp,varlogs,varrun}` (`type: emptyDir`, static `mountPath`, `medium: ""`) in `charts/generic-npm/values.yaml`; verify via `helm template` that only `devshm` retains `medium: Memory`.
- [x] 1.2 Override `persistence.{tmp,varlogs,varrun}` in `media/jellyfin`, `home/mosquitto`, `mirrors/apt-cacher-ng`, `storage/minio`, `default/bad-employee`, and `infrastructure/cloudflare-ddns` (retaining `config` on `medium: Memory` with an explanatory comment); verify with `helm template` / `kubectl kustomize apps`.
- [x] 1.3 Override `persistence.{tmp,varlogs,varrun}` in `torrents/{flaresolverr,jellyfin,lazy-librarian,prowlarr,qbittorrent,radarr,sonarr,transmission,whisparr}` and `web-services/{grafana,homepage,vpn}`; verify with `kubectl kustomize apps`.
- [ ] 1.4 Commit and push Batch 1 scoped files, reconcile affected Flux resources, and confirm all rolled-out pods return `Running/Ready` with only documented `Memory` exceptions in the audit output.

## 2. Retrofit Batch 2 (Stateful & Game Servers)

- [ ] 2.1 Override `persistence.{tmp,varlogs,varrun}` in `infrastructure/redis`, `games/minecraft-router`, `games/palworld`, and `games/valheim` (checking for pre-existing WIP diffs on `valheim` before editing); verify with `kubectl kustomize apps`.
- [ ] 2.2 Commit and push Batch 2 scoped files, reconcile affected Flux resources, and confirm pods return `Running/Ready`.

## 3. Cluster-Wide Verification

- [ ] 3.1 Run the read-only `kubectl` audit command across all namespaces and confirm zero managed `Deployment` or `StatefulSet` workloads report `tmp`, `varlogs`, or `varrun` under `emptyDir.medium: Memory`.

## Workflow follow-up

- Validate with `openspec validate retrofit-workload-ram-hygiene`.
- Archive and sync `workload-ram-hygiene` delta specs into `openspec/specs/` once all batches are verified.
