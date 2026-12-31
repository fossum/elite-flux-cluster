# Design

## Context

See [proposal.md](./proposal.md) — Why for motivation.

Empirical baseline from `scratch/ai_audit_ram_workloads.py` (2026-12-31):
- **24 remaining live workloads** (23 Deployments + 1 StatefulSet) mount `tmp`/`varlogs`/`varrun` as `emptyDir.medium: Memory`:
  - **Shared local chart (`charts/generic-npm`)**: `finance/drizzle-studio-generic-npm`, `finance/momentum-day-trader-generic-npm`.
  - **Low-risk infra/web/media/torrents**:
    - `default/bad-employee-bad-employee-bot` (`apps/default/bad-employee/app/helm-release.yaml`)
    - `home/mosquitto` (`apps/home/mosquitto/app/helm-release.yaml`)
    - `infrastructure/cloudflare-ddns-cloudflareddns` (`apps/infrastructure/cloudflare-ddns/app/helm-release.yaml` — keep `config` `Memory` exception with comment)
    - `media/jellyfin` (`apps/media/jellyfin/app/helm-release.yaml`)
    - `mirrors/apt-cacher-ng` (`apps/mirrors/apt-cacher-ng/app/helm-release.yaml`)
    - `storage/minio` (`apps/storage/minio/app/helm-release.yaml` — currently no running pod)
    - `torrents/flaresolverr`, `torrents/jellyfin`, `torrents/lazy-librarian`, `torrents/prowlarr`, `torrents/qbittorrent`, `torrents/radarr`, `torrents/sonarr`, `torrents/transmission`, `torrents/whisparr`
    - `web-services/grafana`, `web-services/homepage`, `web-services/vpn`
  - **Stateful / player-facing (batch carefully)**:
    - `infrastructure/redis` (StatefulSet)
    - `games/minecraft-router`, `games/palworld`, `games/valheim` (note: check existing uncommitted diff on `valheim` before modifying).

## Decisions

### 1. Fix `charts/generic-npm/values.yaml` instead of duplicating per-app overrides
- **Rationale**: Covers both `finance/drizzle-studio` and `finance/momentum-day-trader` plus every future consumer of `generic-npm` in one edit.

### 2. Roll out in safe, validated batches
- **Batch 1 (Low-risk + shared chart)**: `charts/generic-npm`, `media/jellyfin`, `torrents/*`, `web-services/*`, `home/mosquitto`, `mirrors/apt-cacher-ng`, `infrastructure/cloudflare-ddns`, `default/bad-employee`, `storage/minio`.
- **Batch 2 (Stateful / player-facing)**: `infrastructure/redis`, `games/minecraft-router`, `games/palworld`, `games/valheim` (skipping any uncommitted WIP conflict until cleared).
- **Validation per batch**: `kubectl kustomize apps`, `helm template` on local chart / changed releases, commit & push scoped files only, reconcile Flux, verify pods healthy, and run the read-only `kubectl` audit command.

### 3. Preserve `devshm` and `cloudflare-ddns` `config` exceptions
- **Rationale**: `/dev/shm` is POSIX shared memory; `cloudflare-ddns` `config` holds ephemeral runtime API-token config (`medium: Memory`). Add a brief comment on `cloudflare-ddns` `config` so future audits recognize it as intentional.

## Risks / Trade-offs

- **Brief pod restarts during rollout** → Mitigation: Roll out in batches; keep `games/*` and `infrastructure/redis` in a dedicated batch.
- **Uncommitted WIP on `apps/games/valheim/app/helm-release.yaml`** → Mitigation: Inspect `git diff` first and avoid clobbering unrelated changes.
- **External Helm chart `bad-employee-bot`** → Mitigation: Verify its `values.yaml` schema uses TrueCharts `common` `persistence` before overriding.
