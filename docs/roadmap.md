# Roadmap

Planned work, ready to be turned into GitHub issues. Suggested order: cleanup of unused access first, then backups, then hardening.

## Backups (priority)

- [ ] **Nightly vzdump backups for all LXCs**: snapshot mode, retention 7 daily / 4 weekly. Covers n8n data and the Nextcloud database, which currently live only on the system disk. Today: one weekly job (Sunday 00:30, right after the monthly ZFS trim/scrub at 00:24 so the HDDs wake once) covers all four LXCs, keep-last 4. `backup`
- [ ] **Automatic ZFS snapshots for `DATA/nextcloud`**: vzdump skips bind mounts, and a mirror does not protect against deletion or ransomware. Use sanoid or zfs-auto-snapshot. `backup` `zfs`
- [ ] **Off-site copy**: Proxmox Backup Server or encrypted cloud storage. `backup`
- [ ] **Documented and tested restore**: restore one LXC and Nextcloud on a test machine, record the steps and time in `docs/`. `backup` `docs`

## Security

- [ ] **Remove unused Proxmox API user and role** left over from a deleted test container. `security` `cleanup`
- [ ] **Pin Docker images to full versions**: n8n is pinned to a full version; `nextcloud:34-apache`, `postgres:16-alpine` and `redis:7-alpine` only to their major. Pin by full version or digest for reproducible rebuilds. `security` `docker`
- [ ] **Automate image updates with Renovate**: one PR per new version. `automation` `docker`
- [ ] **Restrict n8n (`:5678`) and Nextcloud (`:80`) to Caddy** with Proxmox firewall rules: they are currently reachable from the whole LAN. `security` `network`
- [ ] **Document Cloudflare Tunnel public hostnames**, or move them to a local `config.yml`: today they only exist in the dashboard. `docs` `network`

## Repository

- [x] **CI on push and pull requests**: gitleaks, sanitization check, shellcheck, Compose and Caddyfile validation, actionlint (`.github/workflows/ci.yml`). `ci`
- [ ] **Translate `export.sh` output to English**. `good first issue`
- [ ] **Add a LICENSE** (e.g. MIT) to allow reuse. `docs`

## Host cleanup

- [x] **Remove duplicate storage entry**: `DATA` and `nas-data` point to the same ZFS pool. Check nothing uses `nas-data` first. `cleanup`
- [x] **Fix stale `/etc/hosts` entry**: the host name still maps to an old IP. `cleanup`

## Next steps

- [ ] **Provision LXCs with Terraform** (`bpg/proxmox` provider), based on `proxmox/lxc/`. `iac`
- [ ] **Configure services with Ansible**: deploy `services/` and env files (Ansible Vault or password manager). Together with Terraform, the whole lab becomes rebuildable from code. `iac`
- [ ] **Monitoring** (Uptime Kuma, or Prometheus + Grafana): alert when a service is down or a certificate fails to renew. `monitoring`
