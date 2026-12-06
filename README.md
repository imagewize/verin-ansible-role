# Verin Ansible role

[![Release](https://img.shields.io/github/v/release/imagewize/verin-ansible-role)](https://github.com/imagewize/verin-ansible-role/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE.md)

Ansible role that gives **Roots Trellis** servers automated, off-site
[restic](https://restic.net) backups. Intended for Ansible Galaxy as **`imagewize.verin`**
(repo: `imagewize/verin-ansible-role`).

Named after **Verin Mathwin** of the Brown Ajah in Robert Jordan's *Wheel of
Time*: the patient keeper of records who quietly made sure what mattered was
written down and survived.

## What it does

Every night, on a systemd timer:

1. Dumps each WordPress site's database with `wp db export` as the Trellis
   `web` user (`--single-transaction --quick`, no table locks on InnoDB).
2. Backs up the dumps, each site's `shared/uploads` and any extra paths to a
   restic repository: encrypted, deduplicated and compressed.
3. Prunes old snapshots by retention (7 daily, 4 weekly, 6 monthly by default).
4. Pings a heartbeat URL on start, success and failure, and emails `mail_admin`
   through the server's sendmail (Trellis msmtp) when a run fails.

Once a week it runs `restic check --read-data-subset=5%`, so a damaged
repository is found before you need it.

Sites come from Trellis' `wordpress_sites`, so every site on the server is
covered with no extra configuration. Code is not backed up: it lives in Git and
Trellis redeploys it.

> **Scope:** built for Trellis servers (Ubuntu 24.04, Bedrock sites under
> `{{ www_root }}/<site>/current`, uploads in `shared/uploads`, WP-CLI, msmtp).
> amd64 and arm64 (Hetzner CAX) are both supported.

## Where the backups go

restic accepts any repository. These three fit a Hetzner server:

| Target | Repository | Off-site? | Notes |
|---|---|---|---|
| **Hetzner Storage Box** (recommended) | `sftp:verin-sftp:verin/<host>` | Yes, separate storage system | Cheap per TB, EU locations. The role creates an SSH key and the `verin-sftp` alias; add the printed public key to the box. |
| **Hetzner Object Storage** or any S3 | `s3:https://fsn1.your-objectstorage.com/<bucket>/<host>` | Yes | Keys in `verin_env` (vaulted). |
| **Hetzner Volume** (block storage) | `/mnt/HC_Volume_<id>/verin` | **No**: same location and project as the server | A fast local copy for quick restores; pair it with an off-site target, don't rely on it alone. |

Hetzner's own server backups (whole-machine images, 7 slots) are a useful extra
layer, but they are not file-level, not off-site and not restorable per site.

## Usage in Trellis

`galaxy.yml` (pinned `src:` + `version:` tag):

```yaml
roles:
  - name: imagewize.verin
    src: https://github.com/imagewize/verin-ansible-role
    version: <release tag>   # latest: see the Release badge above
```

`server.yml`:

```yaml
  roles:
    # ... existing Trellis roles ...
    - { role: imagewize.verin, when: verin_enabled | default(false), tags: [verin] }
```

`group_vars/production/verin.yml`:

```yaml
verin_enabled: true
verin_repository: "sftp:verin-sftp:verin/{{ inventory_hostname }}"
verin_sftp_host: u123456.your-storagebox.de
verin_sftp_user: u123456
verin_password: "{{ vault_verin_password }}"
verin_heartbeat_url: https://hc-ping.com/<uuid>   # Healthchecks.io, or any push monitor
```

`group_vars/production/vault.yml` (`trellis vault edit -f group_vars/production/vault.yml`):

```yaml
vault_verin_password: "<long random string>"
```

Keep a copy of the repository password **outside the server** (a password
manager). Without it the backups cannot be read.

Then:

```bash
trellis provision --tags verin production
```

On the first run with a Storage Box the provision prints the public key and
stops at "repository unreachable". Add the key to the Storage Box (Hetzner
console → Storage Box → SSH keys, with SSH support enabled), then provision
again: the role runs `restic init` and enables the timers.

For S3 / Object Storage:

```yaml
verin_repository: "s3:https://fsn1.your-objectstorage.com/my-backups/{{ inventory_hostname }}"
verin_env:
  AWS_ACCESS_KEY_ID: "{{ vault_verin_s3_key }}"
  AWS_SECRET_ACCESS_KEY: "{{ vault_verin_s3_secret }}"
```

## Monitoring

- **Heartbeat** (`verin_heartbeat_url`): a dead-man's switch. If no success ping
  arrives within the expected window, the monitoring service alerts you. That
  covers the failure an email cannot: the backup never running at all.
  Healthchecks.io URLs work as is (`/start`, `/fail` appended). For Uptime Kuma
  push monitors set `verin_heartbeat_fail_url` explicitly (`...?status=down`).
- **Email** (`verin_alert_email_to`, default `mail_admin`): sent by
  `verin-notify@.service` when the backup or the weekly check fails, with the
  last 60 log lines.

## Day to day

```bash
# Next and last runs
systemctl list-timers 'verin-*'

# Run a backup now and follow it
sudo systemctl start verin-backup.service
sudo journalctl -u verin-backup -f

# restic with this server's settings
sudo verin snapshots
sudo verin stats latest
```

## Restore

```bash
# Everything from the latest snapshot into a scratch dir
sudo verin restore latest --target /tmp/verin-restore

# One site's database from a given snapshot
sudo verin snapshots
sudo verin dump <snapshot-id> /var/backups/verin/example.com.sql > /tmp/example.com.sql
cd /srv/www/example.com/current && sudo -u web wp db import /tmp/example.com.sql

# One site's uploads
sudo verin restore latest --target / --include /srv/www/example.com/shared/uploads
```

Practise a restore on staging or a local copy before you need one. A backup
that has never been restored is a hope, not a backup.

## Variables

All variables and their defaults are in [defaults/main.yml](defaults/main.yml).
The main ones:

| Variable | Default | |
|---|---|---|
| `verin_repository` | `""` | Required. restic repository string. |
| `verin_password` | `""` | Required, vault. Repository password. |
| `verin_env` | `{}` | Extra restic environment (S3 keys, vaulted). |
| `verin_sftp_host` / `verin_sftp_user` / `verin_sftp_port` | `""` / `""` / `23` | Storage Box; writes the `verin-sftp` SSH alias. |
| `verin_sites` | `[]` | Empty = every key of `wordpress_sites`. |
| `verin_backup_databases` / `verin_backup_uploads` | `true` / `true` | |
| `verin_extra_paths` / `verin_exclude` | `[]` / `[]` | |
| `verin_backup_on_calendar` | `*-*-* 02:30:00` | Plus up to 30 min random delay. |
| `verin_keep_daily` / `_weekly` / `_monthly` / `_yearly` | `7` / `4` / `6` / `0` | Retention. |
| `verin_check_on_calendar` / `verin_check_read_data_subset` | `Sun *-*-* 05:00:00` / `5%` | Weekly check. |
| `verin_heartbeat_url` | `""` | Success ping; `/start` and `/fail` derived. |
| `verin_alert_email_to` | `mail_admin` | Empty disables email. |
| `verin_restic_version` | `0.20.0` | Official release binary, SHA256-verified. |

## Files on the server

| Path | |
|---|---|
| `/usr/local/bin/restic` | restic binary |
| `/usr/local/sbin/verin` | restic wrapper with the repository settings |
| `/usr/local/sbin/verin-backup`, `verin-check`, `verin-notify` | run by the systemd units |
| `/etc/verin/env`, `/etc/verin/password` | repository settings and password (root, 0600) |
| `/var/backups/verin/` | latest database dumps (web user, 0700), also a quick local copy |
| `/etc/systemd/system/verin-*.{service,timer}` | units and timers |

## License

MIT, see [LICENSE.md](LICENSE.md).
