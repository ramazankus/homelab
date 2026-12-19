# Homelab

Self-hosted services on a single Proxmox VE node, exposed through a Cloudflare Tunnel with no open inbound ports.

This repo holds the configuration needed to rebuild the setup. Secrets, domain names and hardware identifiers are kept out of it (see [Secrets](#secrets)).

## Architecture

```mermaid
flowchart LR
    user([Internet]) --> cf[Cloudflare]
    cf -- outbound tunnel --> cfd[cloudflared<br/>LXC 101]
    cfd --> caddy[Caddy<br/>LXC 100]
    caddy -- n8n.DOMAIN --> n8n[n8n<br/>LXC 102]
    caddy -- nextcloud.DOMAIN --> nc[Nextcloud<br/>LXC 103]
    nc --- zfs[(ZFS mirror<br/>DATA/nextcloud)]
    caddy -. DNS-01 .-> cfapi[Cloudflare API]
    admin([Admin]) -- Tailscale --> pve[Proxmox host]
```

- **Ingress**: `cloudflared` keeps an outbound tunnel to Cloudflare, so the router has no port forwarding.
- **Routing and TLS**: Caddy terminates HTTPS with a wildcard certificate (`*.DOMAIN`) obtained through the DNS-01 challenge, then routes each subdomain to its service. Unknown subdomains are dropped.
- **Admin access**: Proxmox UI and SSH are only reachable on the LAN or through Tailscale.

## Services

| ID | Name | IP | Role | Stack |
|---|---|---|---|---|
| 100 | caddy | 192.168.1.201 | Reverse proxy, TLS | Caddy 2 custom build (Cloudflare DNS module), Tailscale |
| 101 | cloudflared | 192.168.1.202 | Cloudflare Tunnel | cloudflared from Cloudflare's apt repo, daily auto-update timer |
| 102 | n8n | 192.168.1.203 | Workflow automation | Docker Compose, n8n 2.x (pinned) |
| 103 | nextcloud | 192.168.1.204 | Files, calendar, contacts | Docker Compose: Nextcloud 34 (pinned major), PostgreSQL 16, Redis 7, cron every 30 min |

All containers are unprivileged Debian 12 LXCs with static IPs and start on boot.

## Infrastructure

**Host**: Proxmox VE 9, single NIC bridged on `vmbr0` (`192.168.1.200`).

**Storage**

| Pool | Type | Used for |
|---|---|---|
| `local-lvm` | LVM-thin (system disk) | LXC root filesystems |
| `DATA` | ZFS mirror, 2 × 8 TB | Nextcloud data (`DATA/nextcloud`, 2 TB quota) |
| `backup-data` | Directory on `DATA` (`/DATA/backup`) | vzdump backups only |

**LXC resources**

| ID | vCPU | RAM | Disk | Notable settings |
|---|---|---|---|---|
| 100 | 1 | 512 MB | 4 GB | `/dev/net/tun` passed through for Tailscale |
| 101 | 1 | 512 MB | 4 GB | |
| 102 | 2 | 2 GB | 16 GB | `nesting` + `keyctl` for Docker |
| 103 | 2 | 4 GB | 16 GB | `nesting` + `keyctl`, ZFS dataset bind-mounted at `/mnt/ncdata` |

**Power management**: the goal is a low idle draw, with the HDDs asleep whenever Nextcloud is not in use.

| What | Setting | Where |
|---|---|---|
| CPU | `powersave` governor + `balance_performance` EPP (amd-pstate-epp) | `host/systemd/cpu-powersave.service` |
| PCIe | ASPM policy `powersupersave` | `host/grub-cmdline` |
| NVMe (system disk) | Default APST (all idle states allowed). Earlier dropouts went away with firmware `8B2QJXD7`; if they come back, add `nvme_core.default_ps_max_latency_us=10000` to the kernel command line | `host/grub-cmdline` |
| HDDs (`DATA`) | Spin down after 30 min idle (`hdparm -S 241`, timer kept by the disk firmware) | `host/systemd/hdd-spindown.service` |
| smartd | Polls every 3 h (`-i 10800`) and skips sleeping disks (`-n standby` in `smartd.conf`); a 30 min poll would reset the disks' idle timer forever | `host/smartmontools` |
| ZFS | `atime=off` on `DATA` | `zfs set atime=off DATA` |
| Proxmox HA | `pve-ha-lrm` and `pve-ha-crm` disabled (single node, no HA resources) | `systemctl disable --now` |
| Nextcloud | Log files on the SSD (`nc_logs` volume), app store disabled (its catalog cache lives on the HDDs), Text rich workspaces disabled (`text workspace_available=0`: otherwise every desktop-client discovery reads each folder's `Readme.md`), background jobs every 30 min, maintenance window from 23:00 UTC (`maintenance_window_start=23`) | `services/nextcloud/` |
| Scheduling | Sunday wake-ups grouped around midnight: ZFS trim/scrub at 00:24 (`/etc/cron.d/zfsutils-linux`), vzdump at 00:30, Nextcloud maintenance window from 00:00 (winter) / 01:00 (summer) | `/etc/pve/jobs.cfg` |

To turn the Nextcloud app store back on: `pct exec 103 -- docker exec -u www-data nextcloud php occ config:system:set appstoreenabled --value=true --type=boolean`.

## Repository layout

```
host/          Proxmox network and storage definitions, kernel command line,
               smartd options, power-management units (host/systemd/)
proxmox/lxc/   LXC configs (MAC addresses masked)
services/      Per-service config + .env.example
scripts/       export.sh: pulls configs from the host and sanitizes them
               check-sanitized.sh: static leak check, also run in CI
docs/          Roadmap
```

## Secrets

Config files only reference variables (`${VAR}` in Compose, `{$VAR}` in the Caddyfile). Real values live on the host in root-only files (`chmod 600`) and in a password manager, never in Git. Every service ships a `.env.example`; [SECRETS.md](SECRETS.md) lists what to fill in.

Four safeguards stop leaks:
- `.gitignore` excludes env files, keys and certificates.
- `scripts/export.sh` fails if it finds a secret, the real domain, an e-mail, a MAC address or a disk serial.
- A [gitleaks](https://github.com/gitleaks/gitleaks) pre-commit hook blocks commits containing secrets.
- CI re-runs gitleaks on the full history and `check-sanitized.sh` on every push and pull request.

## Updating the repo

```bash
./scripts/export.sh    # read-only on the host: pull, sanitize, check
git diff               # review, then commit
```

First-time setup of the hook: `brew install gitleaks pre-commit && pre-commit install`.

## Rebuild

1. Install Proxmox VE and import or recreate the `DATA` pool (`host/storage.cfg`). Apply the host settings: kernel command line from `host/grub-cmdline` (then `update-grub`), `smartd_opts` from `host/smartmontools`, units from `host/systemd/` (`systemctl enable --now`), `zfs set atime=off DATA`, and disable `pve-ha-lrm` / `pve-ha-crm`.
2. Recreate each LXC from `proxmox/lxc/` (Proxmox assigns new MAC addresses).
3. Copy `services/` to the containers: Caddyfile → `/etc/caddy/`, `override.conf` → `/etc/systemd/system/caddy.service.d/`, cloudflared units → `/etc/systemd/system/`, Compose projects and `crontab-www-data` → `/opt/<service>/`.
   - **cloudflared**: add Cloudflare's apt repo first, otherwise the update timer never finds a new version:
     ```bash
     curl -fsSL https://pkg.cloudflare.com/cloudflare-public-v2.gpg -o /usr/share/keyrings/cloudflare-public-v2.gpg
     cp services/cloudflared/cloudflared.list /etc/apt/sources.list.d/
     apt-get update && apt-get install cloudflared
     systemctl daemon-reload && systemctl enable --now cloudflared cloudflared-update.timer
     ```
   - **Caddy**: install the `caddy` apt package, then keep the custom build out of apt's way (a plain `apt upgrade` would otherwise replace it with the stock binary, which has no Cloudflare module and fails to start):
     ```bash
     caddy add-package github.com/caddy-dns/cloudflare
     cp -a /usr/bin/caddy /usr/bin/caddy.custom
     dpkg-divert --divert /usr/bin/caddy.default --rename /usr/bin/caddy
     update-alternatives --install /usr/bin/caddy caddy /usr/bin/caddy.default 10
     update-alternatives --install /usr/bin/caddy caddy /usr/bin/caddy.custom 50
     apt-get install --reinstall caddy
     ```
     To update the custom build later: `caddy upgrade` (keeps the module), then `systemctl restart caddy`.
4. Restore each env file from the password manager.
5. Restore data from backups, then `docker compose up -d` / `systemctl start`.

## Roadmap

See [docs/roadmap.md](docs/roadmap.md).
