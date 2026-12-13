# Secrets

Variable names only. Real values are stored in root-only files on the host (`chmod 600`) and backed up in a password manager.

| Service | File on the host | Variables |
|---|---|---|
| Caddy | `/etc/caddy/caddy.env` | `DOMAIN`, `ACME_EMAIL`, `CF_API_TOKEN` |
| cloudflared | `/etc/cloudflared/token` | Tunnel token (raw value, not `KEY=VALUE`) |
| n8n | `/opt/n8n/.env` | `DOMAIN`, `N8N_ENCRYPTION_KEY` |
| Nextcloud | `/opt/nextcloud/.env` | `DOMAIN`, `POSTGRES_PASSWORD`, `REDIS_PASSWORD`, `NEXTCLOUD_ADMIN_USER`, `NEXTCLOUD_ADMIN_PASSWORD` |

## Critical values

Losing these makes backups useless:

- **`N8N_ENCRYPTION_KEY`**: without it, every credential stored in n8n is unreadable.
- **`POSTGRES_PASSWORD`**: must match the database being restored.

Everything else can be regenerated: Cloudflare tokens from the dashboard, the Redis password at will.

## Never in this repo

- Env files, tokens, private keys, certificates
- `/etc/pve/priv/`, SSH keys, Tailscale state
- Nextcloud `config.php` (holds its own secrets)
- Application data: Docker volumes, databases, `/DATA/nextcloud`
