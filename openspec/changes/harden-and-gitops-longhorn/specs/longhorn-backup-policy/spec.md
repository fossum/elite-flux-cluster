# Spec Delta

## Purpose

Restricts Longhorn recurring NFS backups to explicitly opted-in durable volumes while keeping nightly filesystem trimming active on all volumes and configuring resilient backup execution timeouts.

## ADDED Requirements

### Requirement: Recurring NFS backups are opt-in via the backup group
Longhorn `weekly-nfs-backup` and `monthly-nfs-backup` `RecurringJob` resources SHALL belong only to `groups: ["backup"]` rather than `default`, so newly provisioned ephemeral or log volumes are excluded from NFS backups unless explicitly labeled `recurring-job-group.longhorn.io/backup=enabled`.

#### Scenario: Ephemeral and log PVCs are excluded from backups
- **WHEN** `weekly-nfs-backup` or `monthly-nfs-backup` executes
- **THEN** Prometheus metrics, Loki logs, Alertmanager state, CNPG `pg_wal` disks, and `torrents/transmission-incomplete` are skipped

#### Scenario: Durable stateful PVCs remain backed up
- **WHEN** a durable stateful volume carries `recurring-job-group.longhorn.io/backup=enabled`
- **THEN** `weekly-nfs-backup` and `monthly-nfs-backup` include that volume on schedule

### Requirement: Nightly filesystem trim remains active for all volumes
The Longhorn `trim` (`filesystem-trim`) `RecurringJob` SHALL remain in `groups: ["default"]` so attached volumes continue reclaiming sparse blocks daily even when excluded from NFS backups.

#### Scenario: Volume excluded from backups still trims nightly
- **WHEN** a volume lacks `recurring-job-group.longhorn.io/backup=enabled` but belongs to `default`
- **THEN** the nightly `trim` job still executes against that volume

### Requirement: Backup execution timeout tolerates transient start delays
Longhorn SHALL configure `backup-execution-timeout` to at least `10` minutes so transient queueing or engine startup delays do not abort the entire sequential recurring backup job.

#### Scenario: Slow backup start does not immediately fail the job
- **WHEN** a backup snapshot takes longer than `1` minute but less than `10` minutes to begin uploading
- **THEN** Longhorn continues waiting instead of failing the recurring backup job
