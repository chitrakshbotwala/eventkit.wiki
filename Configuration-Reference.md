# Configuration Reference

## Server (`apps/server/.env`)

| Variable                                     | Notes                                                                                                                                                                                          |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NODE_ENV`                                   | `production` enforces the settings below and disables placeholder artifacts                                                                                                                    |
| `PUBLIC_BASE_URL`                            | The server's public address, e.g. `https://event.example.org`: your domain, not the VPS IP. `https://` required in production. See [Choosing the server address](Deploying-the-Server#choosing-the-server-address) |
| `DATABASE_URL`                               | `file:./dev.db` (SQLite) or `postgresql://...` (see [Deploying](Deploying-the-Server))                                                                                                    |
| `DATA_DIR`                                   | Manifest cache, LAN mirror (`mirror/`) and desktop updates (`updates/`)                                                                                                                        |
| `MANIFEST_SIGNING_KEY`                       | Ed25519 private key (from `pnpm keys:gen`). Keep it secret                                                                                                                                     |
| `MIN_APP_VERSION`                            | Older desktop apps are refused at readiness                                                                                                                                                    |
| `EVENT_SLUG`, `EVENT_NAME`, `EVENT_TIMEZONE` | Single event per deployment                                                                                                                                                                    |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`   | Google OAuth "Web application" client for attendee sign-in. Required in production. See [Google sign-in setup](Google-Sign-In-Setup)                                                          |
| `CONTACT_HINT`                               | Shown when a Google account is not on the RSVP list                                                                                                                                            |
| `SUPERADMIN_EMAIL`, `SUPERADMIN_PASSWORD`    | First superadmin, created by the seed                                                                                                                                                          |
| `TRUST_PROXY`                                | `true` behind a reverse proxy, so rate limits see client IPs                                                                                                                                   |
| `ADMIN_ORIGINS`                              | Extra origins allowed to call admin APIs (the Vite dev server)                                                                                                                                 |
| `GITHUB_TOKEN`                               | Optional. Raises the GitHub API limit for the manifest resolver                                                                                                                                |

## Desktop build (`apps/desktop/.env`, baked in at build time)

| Variable                     | Notes                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------ |
| `MAIN_VITE_API_BASE_URL`     | The event server. Packaged builds refuse anything but `https://` (or localhost)      |
| `MAIN_VITE_MANIFEST_PUBKEYS` | Comma-separated Ed25519 public keys. Several keys allow rotation without a new build |
| `MAIN_VITE_UPDATE_REPO`      | `owner/repo` whose GitHub Releases feed auto-update. Set by the release workflow     |
| `MAIN_VITE_MAC_SIGNED`       | `1` for Developer ID-signed Mac builds; macOS auto-update is off otherwise           |

## Admin settings (stored in the database)

These are changed in the admin site under **Settings**, not in `.env`:

- pinned Flutter version and per-component toggles;
- Android packages and NDK;
- minimum free disk space and minimum app version;
- starter project (and the optional LAN mirror URL);
- admin users and 2FA.

Production `.env` template: [`deploy/server.env.example`](https://github.com/chitrakshbotwala/eventkit/tree/server/deploy/server.env.example).
