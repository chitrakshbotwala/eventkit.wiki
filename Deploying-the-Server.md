# Deploying the Server (VPS)

## Choosing the server address

`PUBLIC_BASE_URL` is the HTTPS address of your server: a **hostname you control** that points at the VPS, such as `https://event.example.org`. It is not the VPS's IP address, because:

- Google sign-in only accepts redirect URIs on a real domain (public top-level domain, listed under Authorized domains), never a bare IP.
- Caddy gets the HTTPS certificate for that hostname automatically.
- The address is baked into the desktop installers, so a hostname lets you move to another VPS later by changing DNS only.

To get one, buy a domain (any registrar, roughly $10 a year) or use a subdomain of one you or your community already have. Then add an **A record** pointing at the VPS's public IP (shown in your VPS provider's dashboard, or run `curl -4 ifconfig.me` on the VPS). Check it with `nslookup event.example.org` before starting Caddy.

Use exactly the same value, with no trailing slash, everywhere:

| Where                         | Value                                                                   |
| ----------------------------- | ----------------------------------------------------------------------- |
| `apps/server/.env` on the VPS | `PUBLIC_BASE_URL=https://event.example.org`                             |
| `deploy/Caddyfile`            | `event.example.org {`                                                   |
| GitHub repository variable    | `EVENTKIT_SERVER_URL=https://event.example.org` (baked into installers) |
| Google OAuth client           | redirect URI `https://event.example.org/auth/google/callback`           |

Pick it before building installers: changing it later means rebuilding them and every attendee reinstalling.

## Steps

A small VPS is enough: 1 vCPU, 1–2 GB RAM, Ubuntu 24.04. Allow some bandwidth for the installer downloads it hosts (about 100 MB per attendee); the toolchain itself comes from the upstream CDNs, not the VPS. The server is one Node process behind Caddy, which handles HTTPS automatically. It uses SQLite on local disk. Commands are for Ubuntu and run as root unless noted.

1. **DNS.** Point an A (and AAAA, if the VPS has IPv6) record for your chosen hostname, for example `event.example.org`, at the VPS's IP. See [Choosing the server address](Deploying-the-Server#choosing-the-server-address).
2. **Packages.**
   ```sh
   curl -fsSL https://deb.nodesource.com/setup_22.x | bash -
   apt-get install -y nodejs git sqlite3 debian-keyring debian-archive-keyring apt-transport-https
   curl -1sLf https://dl.cloudsmith.io/public/caddy/stable/gpg.key | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
   curl -1sLf https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt > /etc/apt/sources.list.d/caddy-stable.list
   apt-get update && apt-get install -y caddy
   corepack enable
   ```
3. **User and code.**
   ```sh
   useradd --system --create-home --home-dir /opt/eventkit --shell /bin/bash eventkit
   install -d -o eventkit -g eventkit /var/lib/eventkit /var/lib/eventkit/data
   sudo -u eventkit git clone -b server https://github.com/chitrakshbotwala/eventkit /opt/eventkit
   ```
4. **Configure.** As `eventkit`, copy `deploy/server.env.example` to `apps/server/.env`, run `chmod 600`, and fill it in:
   - `PUBLIC_BASE_URL`;
   - `MANIFEST_SIGNING_KEY` (from `node scripts/gen-keys.mjs --print` on any machine);
   - `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`;
   - `SUPERADMIN_EMAIL` and `SUPERADMIN_PASSWORD`.
5. **Build and initialise** (as `eventkit`, in `/opt/eventkit`):
   ```sh
   pnpm install --frozen-lockfile
   pnpm --filter @eventkit/admin build && pnpm --filter @eventkit/server build
   pnpm --filter @eventkit/server exec prisma db push      # creates the SQLite database
   pnpm --filter @eventkit/server db:seed                  # first superadmin, no demo data in production
   ```
6. **Run.**
   ```sh
   cp /opt/eventkit/deploy/eventkit.service /etc/systemd/system/
   systemctl daemon-reload && systemctl enable --now eventkit
   cp /opt/eventkit/deploy/Caddyfile /etc/caddy/Caddyfile   # set your hostname in it first
   systemctl reload caddy
   ```
   Open `https://event.example.org`, sign in as the superadmin and turn on 2FA.
7. **Updates.** Run `/opt/eventkit/deploy/update.sh` as `eventkit`, then `systemctl restart eventkit`.
8. **Backups.** `deploy/backup.sh` makes a consistent SQLite copy plus `DATA_DIR`. Schedule it hourly from cron and copy the backups off the machine.

Postgres is optional, for example when you want a managed database. Run `pnpm --filter @eventkit/server db:pg`, set `DATABASE_URL=postgresql://...`, and use `--schema prisma/schema.postgres.prisma` with `prisma db push` and `prisma generate`. Live updates (SSE) and a few safeguards live in memory, so run exactly one server process.

## Files in `deploy/`

| File | Purpose |
| --- | --- |
| [`Caddyfile`](https://github.com/chitrakshbotwala/eventkit/tree/server/deploy/Caddyfile) | HTTPS reverse proxy with an automatic Let's Encrypt certificate |
| [`eventkit.service`](https://github.com/chitrakshbotwala/eventkit/tree/server/deploy/eventkit.service) | Hardened systemd unit: read-only system, state only in `/var/lib/eventkit` |
| [`server.env.example`](https://github.com/chitrakshbotwala/eventkit/tree/server/deploy/server.env.example) | Production `.env` template |
| [`update.sh`](https://github.com/chitrakshbotwala/eventkit/tree/server/deploy/update.sh) | `git pull --ff-only`, then install, build and apply the schema |
| [`backup.sh`](https://github.com/chitrakshbotwala/eventkit/tree/server/deploy/backup.sh) | Consistent SQLite backup plus the data directory, keeping the newest 48 |

## Useful commands on the VPS

```sh
systemctl status eventkit          # is it running?
journalctl -u eventkit -f          # live server logs (JSON)
sudo -u eventkit /opt/eventkit/deploy/update.sh && systemctl restart eventkit
sudo -u eventkit pnpm --dir /opt/eventkit --filter @eventkit/server admin:create   # reset an admin
```
