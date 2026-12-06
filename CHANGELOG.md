# Changelog

Role versions are git tags (`vX.Y.Z`); the restic version lives in
`defaults/main.yml` as `verin_restic_version`.

## v0.1.0 — 2026-12-06

First release. Not yet run on a server: render-checked, shellchecked and
syntax-checked only.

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
