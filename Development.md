# Development

You need Node.js 22.12+ and pnpm 10 (`corepack enable` provides pnpm). With Nix, `nix-shell` provides both, plus everything Electron and Prisma need. On Linux, including NixOS, it is an FHS environment, so the binaries pnpm downloads run unpatched.

```sh
pnpm install
pnpm bootstrap      # copies .env files, generates the manifest signing keys, creates and seeds the SQLite DB
pnpm dev:simulate   # server :8080, admin site :5173, desktop app in simulate mode
```

- **Admin site.** Open http://localhost:5173. Sign in as `admin@example.org` / `change-me-please-now` (superadmin) or `volunteer@example.org` / `volunteer-dev-password` (scanner only).
- **Desktop app.** Click **Continue with Google**. Without `GOOGLE_CLIENT_ID`, the browser shows a development page instead of Google: pick `dev@example.com` or any seeded RSVP.
- **Simulate mode.** Installs are faked with realistic timing, so you can run the whole flow on your own machine without touching your toolchain. The flow is: setup, then readiness, then the QR, then scanning in the admin, then phase 2. Optional flags:
  - `--simulate-fail=flutter:download,android:install` injects failures.
  - `--simulate-flaky` drops each download once mid-way, so you can watch it resume.
  - `--simulate-speed=4` runs the simulation faster.
- **Real mode.** `pnpm dev` (without `:simulate`) runs the real installers against your machine. It only works once the manifest is resolved (Admin → Settings → Manifest → Refresh), because placeholder artifacts are refused outside simulate mode.

| Command                                           | What it does                                                                                         |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `pnpm dev` / `pnpm dev:simulate`                  | Run server, admin and desktop together                                                               |
| `pnpm dev -- --only=server,admin`                 | Run a subset                                                                                         |
| `pnpm test`                                       | Unit and integration tests (Vitest)                                                                  |
| `pnpm lint` / `pnpm typecheck` / `pnpm format`    | ESLint, `tsc`, Prettier                                                                              |
| `pnpm build`                                      | Build shared, server, admin and desktop                                                              |
| `pnpm bootstrap`                                  | First-time setup: .env files, keys, database, seed data (not `pnpm setup`, which is a pnpm built-in) |
| `pnpm keys:gen`                                   | New Ed25519 manifest key pair                                                                        |
| `pnpm --filter @eventkit/server admin:create`     | Create or reset an admin user                                                                        |
| `pnpm --filter @eventkit/server manifest:resolve` | Resolve upstream versions and hashes from the CLI                                                    |
| `pnpm --filter @eventkit/server mirror:sync`      | Download every manifest artifact into the mirror                                                     |
| `pnpm --filter @eventkit/desktop dist:win`        | Build installers (`dist:mac`, `dist:linux`)                                                          |
| `node scripts/split-branches.mjs`                 | Rebuild the `server` and `desktop` branches                                                          |


## Testing

- `pnpm test` runs about 180 tests:
  - shared: crypto, QR windows, hash chain, compliance policy, parsers;
  - server: Google sign-in (PKCE, replay, expiry, RSVP matching, ID-token checks), admin, manifest signing, readiness gate, idempotent scan, phase-2 tamper cases, using real SQLite;
  - desktop: OAuth loopback listener, resumable downloader, setup engine state machine, env and PATH persistence, Windows quoting, network probes, local log.
- `windows.test.ts` only runs on Windows. CI covers it.
- Use `pnpm dev:simulate` with `--simulate-fail` and `--simulate-flaky` for end-to-end UI flows.
- The **Real setup test** workflow runs the real installers against real upstreams on fresh Windows, macOS, Ubuntu and Arch machines (`EVENTKIT_SETUP_TEST=<file>` makes a packaged build run setup without sign-in, check it with the readiness rules and write a report). Run it before an event and after changing the toolchain settings.
