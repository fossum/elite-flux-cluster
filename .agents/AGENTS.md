# Workspace Coding Rules

This document provides instructions for AI agents to effectively contribute to this GitOps repository.

## Architecture Overview

This is a Kubernetes GitOps repository managed by [FluxCD](https://fluxcd.io/). The cluster state is defined declaratively through YAML manifests in this repository.

- **Core Technology**: Kubernetes, FluxCD, Helm, Kustomize, and SOPS for secrets management.
- **Repository Structure**:
  - `apps/`: Contains all application definitions, organized by namespace (e.g., `apps/media`, `apps/games`). Each application is defined by a Flux `HelmRelease` and its associated `Kustomization`.
  - `charts/`: Holds custom, local Helm charts that are not from an external repository.
  - `sources/`: Defines `GitRepository` and `HelmRepository` sources for Flux to pull charts and manifests from.
  - `infrastructure/`: Contains cluster-wide infrastructure components like CRDs, operators, and core services (e.g., `cert-manager`, `cloudnative-pg`).

## Key Patterns & Conventions

### 1. Application Deployment via HelmRelease

Every application is deployed using a Flux `HelmRelease` resource.

- **Location**: `apps/<namespace>/<app-name>/app/helm-release.yaml`
- **Pattern**: A `HelmRelease` defines the chart to use (from a `HelmRepository` or a local `GitRepository` path), the target namespace, and the configuration values.
- **Example**: To deploy Plex, you would edit `apps/media/plex/app/helm-release.yaml`. Changes to the `values` section of this file configure the Plex deployment.

### 2. Configuration Management

Configuration is managed through a combination of `values` blocks within `HelmRelease` files and `ConfigMap`s referenced via `valuesFrom`.

- **`values`**: For static, release-specific configuration.
- **`valuesFrom`**: For injecting values from external `ConfigMap`s. This is used for shared settings or sensitive data that shouldn't be in the main `helm-release.yaml`.
- **Example**: In `apps/games/ark-scorched/app/helm-release.yaml`, the `loadBalancerIP` is injected from a `ConfigMap` named `game-config`.

### 3. Secrets Management with SOPS

All secrets are encrypted in the Git repository using [SOPS](httpss://github.com/getsops/sops) with `age`.

- **File Naming**: Encrypted files must end with `.secret.yaml`.
- **Quoting Values**: All string values in SOPS-encrypted files must be wrapped in double-quotes (e.g. `GEMINI_API_KEY: "value"`) to work correctly and avoid encryption or parsing issues.
- **Workflow**:
  1.  To edit a secret, you must first decrypt it. You can use the `Decrypt File` task in VS Code.
  2.  After making changes, you **must** re-encrypt the file using the `Encrypt File` task.
  3.  Never commit a decrypted secret file.
- **Key File**: The public age key is stored in `age.agekey`.

### 4. Kustomize for Resource Organization

Flux uses `Kustomization` resources to discover and apply manifests.

- **Hierarchy**: There is a top-level `kustomization.yaml` in the `apps/` directory that recursively includes the `kustomization.yaml` files in each application's subdirectory.
- **Adding New Apps**: To add a new application, you must create its directory structure and add a reference to its `kustomization.yaml` in a parent `kustomization.yaml`.

### 5. Ingress Configuration

This cluster uses **NGINX Inc's ingress controller** (`nginx/nginx-ingress`), not the community Kubernetes ingress controller.

- **Standard Ingress**: For HTTP/HTTPS applications, use standard `Ingress` resources with `ingressClassName: external` (or `internal`).
- **HTTPS Backends**: For applications that use HTTPS backends (like Proxmox), you **must** use the `VirtualServer` CRD instead of standard `Ingress` resources.
  - NGINX Inc's ingress controller does not properly support HTTPS backends with standard Ingress resources.
  - Use `VirtualServer` with `tls.enable: true` in the upstream configuration.
  - Example: See `apps/web-services/proxmox/app/virtualserver.yaml`
- **TLS Certificates**: Use cert-manager with `Certificate` resources to provision Let's Encrypt certificates.
  - Production issuer: `thefoss-le-prod`
  - Staging issuer: `thefoss-le-stage` (for testing to avoid rate limits)
  - Let's Encrypt has a rate limit of 5 certificates per exact domain set per week.

### 6. Persistent Storage & Volume Reclaim Policies

All PersistentVolume (PV) resources defined in or provisioned for this GitOps cluster should explicitly enforce `persistentVolumeReclaimPolicy: Retain`.

- **Rationale**: When namespaces or application PVCs are updated, replaced, or deleted by FluxCD during reconciliations, `Retain` ensures that the underlying storage volumes on TrueNAS (NFS/iSCSI) or Longhorn remain intact in a `Released` state rather than being automatically deleted.
- **Recovery Pattern**: Released PVs can be re-bound to new PVCs by clearing their `.spec.claimRef` (`kubectl patch pv <pv-name> -p '{"spec":{"claimRef":null}}'`) to make them `Available`, then creating a PVC specifying `volumeName: <pv-name>`.

### 7. LoadBalancer Services & K3s ServiceLB (klipper-lb)

This cluster uses **MetalLB** exclusively for `LoadBalancer` VIP allocation (`192.168.1.x`, `server-pool`). K3s's built-in ServiceLB (`klipper-lb`) is **disabled cluster-wide** via `disable: [servicelb]` in `/etc/rancher/k3s/config.yaml` on all K3s server nodes (`elite1`, `elite2`, `elite5`).

- **No `svclb-*` DaemonSets**: New `type: LoadBalancer` Services do not need `svccontroller.k3s.cattle.io/enablelb: "false"` because ServiceLB is disabled at the control-plane level.
- **Node Provisioning Guardrail**: Any newly provisioned or rebuilt K3s server node **must** include `servicelb` in its `disable:` list in `/etc/rancher/k3s/config.yaml` so `svclb-*` DaemonSets are never reintroduced (which would bind `hostPort`s across nodes and conflict with host daemons like SSH/DNS or MetalLB).
- **Monitoring**: `K3sServiceLBUnexpectedDaemonSet` in `kube-prometheus-stack` alerts if any `svclb-*` DaemonSet appears in `kube-system`.

### 8. Dedicated GPU & Gaming Workload Placement (`elite-remote-node1`)

The node `elite-remote-node1` is a temporary, high-resource machine (16-core CPU, 150 GiB RAM, Tesla P40 GPU) dedicated to GPU and gaming workloads. It is tainted with `dedicated=gpu-gaming:NoSchedule` and labeled `dedicated=gpu-gaming`.

Workloads must be classified into one of three scheduling patterns:

1. **Soft Preference (Light / Standard Game Servers)**:
   - **Workloads**: Valheim, Minecraft, Palworld.
   - **Configuration**: Use `game-placement-config` via `valuesFrom` providing only `podOptions.tolerations: [{key: dedicated, value: gpu-gaming, effect: NoSchedule}]`.
   - **Behavior**: Kubernetes default `NodeResourcesLeastAllocated` scoring naturally places them on `elite-remote-node1` when online. When `elite-remote-node1` is powered down, they safely reschedule onto `elite1`–`elite5`.
2. **Hard Pinning (Resource-Heavy Workloads)**:
   - **Workloads**: ARK Survival Ascended (`ark-scorched`, `ark-ragnarok`, `ark-aberration`).
   - **Configuration**: Use `ark-placement-config` via `valuesFrom` providing both the toleration AND `podOptions.nodeSelector: { dedicated: "gpu-gaming" }`.
   - **Rationale**: ARK servers require 20–30+ GiB RAM and heavy ephemeral disk space. They must NEVER schedule onto `elite1`–`elite5` to prevent node memory exhaustion, disk filling, or control-plane evictions. If `elite-remote-node1` is powered off, ARK pods must stay `Pending`.
3. **Core Gateways & Reverse Proxies**:
   - **Workloads**: `minecraft-router`.
   - **Configuration**: Do NOT apply the gaming toleration. Routers with static LoadBalancer IPs must stay rooted on always-on cluster nodes (`elite1`–`elite5`).

### 9. CloudNative-PG (CNPG) Tiered Storage & High Availability Guardrails

For all CloudNative-PG database clusters deployed in this repository:

- **Tiered Storage Architecture**:
  - **`walStorage` on Longhorn SSDs**: Always bind `walStorage` to `longhorn` for sub-millisecond `fsync` transaction commits. Size `walStorage.size` to **at least 30Gi**.
  - **`storage` on TrueNAS**: Always bind main heap `storage` (`PGDATA`) to `truenas-nfs-api-csi` (or `truenas-iscsi-csi`) for high-capacity bulk tables and snapshots.
  - **In-Use Resizing**: Configure `resizeInUseVolumes: true` on both tiers.
- **WAL Parameter Alignment**:
  - Keep `archive_timeout` at `15min` (avoid <= 5min to prevent excessive idle WAL segment generation on Longhorn).
  - Cap `max_wal_size: "10GB"` and `wal_keep_size: "2048MB"` to ensure checkpoints recycle local WAL segments before exceeding Longhorn capacity.
  - Always configure Barman S3 archiving (`barmanObjectStore`) to continuously drain local WAL segments to MinIO object storage.
- **Standby Recovery Protocol**: If a standby replica fails `pg_rewind` due to diverged or corrupt WAL segments, resolve by deleting the standby pod and its PVCs. Do not perform manual WAL surgery; allow the CNPG operator to recreate and stream a fresh `pg_basebackup` from the primary. See `.agents/skills/cnpg-gitops-recovery/SKILL.md` for complete playbooks.

### 10. Ad-Hoc Python Execution (`scratch/ai_<task-slug>.py`)

When an AI agent needs to run ad-hoc Python logic (e.g., YAML/JSON inspection, data parsing, or one-off calculations):

- **Write One Script Per Unique Task**: Do **not** run inline `python3 -c "..."` commands, as each unique command triggers a separate custom approval prompt. Instead, write a dedicated, descriptive script at `scratch/ai_<task-slug>.py` for each unique task and execute `python3 scratch/ai_<task-slug>.py` (with optional CLI arguments).
- **Reuse Within the Same Task**: If the same task requires edits or re-runs, update and re-run that same `scratch/ai_<task-slug>.py` file so it only requires one approval for that task.
- **Git Hygiene**: `scratch/ai_*.py` is gitignored so ephemeral task scripts do not dirty `git status`. Never embed hardcoded secrets or credentials in them.

### 11. Workload RAM Hygiene (Avoiding Unnecessary `tmpfs` / `Memory` `emptyDir`)

Cluster nodes have modest memory (`elite3` ~16 GiB, `elite1`/`elite2`/`elite4`/`elite5` ~32 GiB allocatable). Prefer disk-backed or PVC-backed storage over RAM-backed `tmpfs` (`emptyDir.medium: Memory`) for all new and modified workloads:

- **Default to Disk or PVC**: Mount temporary, scratch, cache, transcode, log, and runtime directories as disk-backed `emptyDir: {}` (`medium: ""`) or PVCs (e.g. `truenas-nfs-api-csi` for large media transcode scratch). Because `emptyDir` contents survive container restarts inside the same pod, crashed jobs writing to `tmpfs` leak RAM indefinitely and trigger `OOMKilled`.
- **Override TrueCharts Defaults**: TrueCharts `common`-library charts mount `tmp`, `varlogs`, and `varrun` as `medium: Memory` by default. Every new or modified TrueCharts `HelmRelease` must explicitly override those three mounts to `type: emptyDir` with `medium: ""` and static `mountPath`s (omit `sizeLimit`, which TrueCharts ignores on disk-backed `emptyDir`). See `.agents/skills/truecharts-helm/SKILL.md` for the exact snippet and `apps/media/plex/app/helm-release.yaml` as the reference implementation.
- **Allowed Exceptions**: Only use `emptyDir.medium: Memory` for:
  1. POSIX shared memory (`/dev/shm` / `devshm`),
  2. ephemeral credentials, tokens, or projected TLS/PKI certificates that should not be written to node disk (e.g., runner `config.toml`, SSL cert bundles), or
  3. explicitly justified cases where disk backing causes a functional failure and memory usage is bounded and documented in a comment or design doc.
- **Pre-Deployment Check**: Before committing a new or modified `HelmRelease` or local chart, run `helm template` with effective values and verify no unintended `emptyDir.medium: Memory` volumes are rendered.

## Developer Workflow

1.  **Modify YAML**: Make changes to `HelmRelease` files, `ConfigMap`s, or other Kubernetes manifests.
2.  **Handle Secrets**: If editing secrets, decrypt the `.secret.yaml` file, make your changes, and re-encrypt it.
3.  **Commit and Push**: Commit your changes to the Git repository.
4.  **Reconcile**: Flux will automatically detect the changes and apply them to the cluster. You can force an immediate reconciliation with the command:
    ```bash
    flux reconcile kustomization <name> --with-source
    ```

## TrueCharts Guidelines
- **Static mountPath**: Always use static, hard-coded strings for `mountPath` in `persistence` configurations. Do not use dynamic template expressions pointing to container environment variables.
- **Workload Security**: Containers requiring elevated permissions (e.g. Selenium/Xvfb) should override `securityContext` settings to run as root (`runAsUser: 0`) and disable read-only filesystem restrictions (`readOnlyRootFilesystem: false`) as a last resort. Always prefer to fix the upstream chart to use a non-root user and read/write volumes instead.