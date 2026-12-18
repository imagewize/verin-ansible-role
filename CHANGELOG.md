# Changelog

Role versions are git tags (`vX.Y.Z`); the restic version lives in
`defaults/main.yml` as `verin_restic_version`.

## v0.1.1 — 2026-12-18

### Fixed

- Read facts through `ansible_facts.*` (`architecture`, `fqdn`) instead of the
  injected `ansible_*` variables. Trellis v1.35.0 sets
  `inject_facts_as_vars = False` in `ansible.cfg`, which left
  `ansible_architecture` undefined and failed the restic install.

## v0.1.0 — 2026-12-06

First release. Tested on a Trellis dev VM (Lima, Ubuntu 24.04, arm64, three
Bedrock sites, local repository): provision, backup (2.2 GiB of dumps and
uploads, 1.5 GiB stored), prune, a 100% `restic check`, failure email to
mailpit, and restores (a byte-identical database dump, an uploads file, and a
dump imported into a scratch database). Then on a production Trellis server
(Hetzner arm64, three sites) against Hetzner Object Storage over S3: first run
2.13 GiB read, 1.51 GiB stored in 28 s, a restored database dump identical to
the original (SHA-256), and a clean `restic check`. Not yet run against a
Storage Box (SFTP) repository.

### Added

- restic install from the official release (amd64 and arm64), SHA256-verified,
  pinned to 0.20.0.
- Nightly `verin-backup.timer`: `wp db export` per Trellis site as the web user,
  restic backup of the dumps, `shared/uploads` and `verin_extra_paths`, then
  `forget --prune` by daily/weekly/monthly/yearly retention.
- Weekly `verin-check.timer`: `restic check --read-data-subset=5%`.
- Repository init only on restic exit code 10; any other failure stops the
  provision with a hint.
- Hetzner Storage Box support: ed25519 key for root, printed public key,
  `verin-sftp` SSH alias on port 23.
- Heartbeat pings (start, success, fail) and failure email through the box's
  sendmail to `mail_admin` via `verin-notify@.service`.
- `verin` wrapper: restic with this server's repository settings.
- Uploads come from `shared/uploads`, falling back to the resolved
  `current/web/app/uploads` on development VMs, which have no `shared/uploads`.
- Backup and check run `restic unlock` first (stale locks only, such as one left
  by a killed run) and wait up to `verin_retry_lock` (2h) for each other's lock.
