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
| 100 | caddy | 192.168.1.201 | Reverse proxy, TLS | Caddy 2 + Cloudflare DNS module, Tailscale |
| 101 | cloudflared | 192.168.1.202 | Cloudflare Tunnel | cloudflared, daily auto-update timer |
| 102 | n8n | 192.168.1.203 | Workflow automation | Docker Compose |
| 103 | nextcloud | 192.168.1.204 | Files, calendar, contacts | Docker Compose: Nextcloud, PostgreSQL 16, Redis 7, cron |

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

## Repository layout

```
host/          Proxmox network and storage definitions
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

1. Install Proxmox VE and import or recreate the `DATA` pool (`host/storage.cfg`).
2. Recreate each LXC from `proxmox/lxc/` (Proxmox assigns new MAC addresses).
3. Copy `services/` to the containers: Caddyfile → `/etc/caddy/`, `override.conf` → `/etc/systemd/system/caddy.service.d/`, cloudflared units → `/etc/systemd/system/`, Compose projects → `/opt/<service>/`.
4. Restore each env file from the password manager.
5. Restore data from backups, then `docker compose up -d` / `systemctl start`.

## Roadmap

See [docs/roadmap.md](docs/roadmap.md).
