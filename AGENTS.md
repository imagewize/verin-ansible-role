# AGENTS.md — Verin Ansible role (`imagewize.verin`)

House rules for working on this role. The role installs restic and a nightly
backup of every Trellis WordPress site (database dumps + `shared/uploads`) to a
restic repository, with retention, a weekly check, a heartbeat and failure
email. It is consumed through the Trellis `galaxy.yml` (pinned `src:` +
`version:`), never vendored into a Trellis repo.

## Layout

```
meta/        role_name verin, namespace imagewize, MIT
defaults/    every variable; sites default to the keys of wordpress_sites
tasks/       restic install, dirs + secrets, SFTP key + alias, scripts,
             repository init, systemd units + timers
templates/   env.j2, verin.sh.j2 (restic wrapper), verin-backup.sh.j2,
             verin-check.sh.j2, verin-notify.sh.j2, systemd units/timers
```

## Rules

- Secrets only via vault vars (`verin_password`, values in `verin_env`); they
  are written root-only 0600 with `no_log`. Defaults stay `""` / `{}`.
- restic comes from the official GitHub release, verified against the release's
  `SHA256SUMS`, pinned by `verin_restic_version`. Minimum 0.17: the role relies
  on exit code 10 ("repository does not exist") to decide on `restic init`.
- Never `restic init` on any other exit code: a wrong password or an
  unreachable host must stop the provision, not create a second repository.
- Keep Trellis conventions: sites from `wordpress_sites`, paths from
  `www_root`, dumps as `web_user` through WP-CLI (Bedrock's `wp-cli.yml` sets
  the path), email through the box's sendmail and `mail_admin`. No second mail
  relay, no database credentials of our own.
- No Ansible collections beyond `ansible.builtin`: Trellis projects should not
  need extra `requirements.yml` entries for this role.
- The backup script exits non-zero on any partial failure (one site's dump
  failing still backs up the rest), so the heartbeat gets `/fail` and the
  email fires. Don't swallow errors to keep a run "green".
- A Hetzner Volume is documented as a local copy, never as off-site.
- Bash templates must pass `shellcheck` once rendered. Jinja treats `{#` as a
  comment start, so bash `${#array[@]}` needs `{% raw %}`.

## Testing

Render check (no server needed): render every template with jinja2 and sample
Trellis vars, then `shellcheck -s bash` the four scripts and
`ansible-playbook --syntax-check` a play that includes the role.

Real test: wire it into a Trellis project on a feature branch (on this machine
`~/code/imagewize.com/trellis`), `galaxy.yml` + guarded role line in
`server.yml`, a local repository path for development
(`verin_repository: /var/backups/verin-repo`), then
`trellis provision --tags verin development`, `sudo systemctl start
verin-backup`, `sudo verin snapshots`, and a restore of one database into a
scratch dir.

## Publishing

Push `main` + tag (`vX.Y.Z`), create the GitHub release with the tag as the
title and the summary in the notes. Later, import on galaxy.ansible.com as
`imagewize.verin`.
