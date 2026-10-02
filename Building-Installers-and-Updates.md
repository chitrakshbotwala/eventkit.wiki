# Building Installers and Updates

## One-time GitHub setup

The release workflow bakes two values into the app. Set them as **repository variables**: Settings → Secrets and variables → Actions → **Variables** tab.

| Variable | Value | Where it comes from |
| --- | --- | --- |
| `EVENTKIT_SERVER_URL` | `https://event.example.org` | Your server's public HTTPS address: the same value as `PUBLIC_BASE_URL` on the VPS |
| `EVENTKIT_MANIFEST_PUBKEYS` | base64 Ed25519 public key(s), comma-separated | The **public** half from `node scripts/gen-keys.mjs --print` |

```sh
gh variable set EVENTKIT_SERVER_URL --body "https://event.example.org"
gh variable set EVENTKIT_MANIFEST_PUBKEYS --body "<public key>"
```

> **Only the public key goes to GitHub.** The private `MANIFEST_SIGNING_KEY` belongs only in the server's `.env`. Anyone holding it could tell every laptop to install anything. Both halves must come from the same `gen-keys` run.

Optional signing secrets (see "Code signing" below):
- Windows: `WIN_CSC_LINK`, `WIN_CSC_KEY_PASSWORD`
- macOS: `MAC_CSC_LINK`, `MAC_CSC_KEY_PASSWORD`, `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID`

## Cutting a release

1. Bump `apps/desktop/package.json` → `version` on `main` and push. CI then syncs the `desktop` branch.
2. Tag the `desktop` branch and push the tag:
   ```sh
   git fetch origin desktop && git tag v0.2.0 origin/desktop && git push origin v0.2.0
   ```
3. The **Release desktop app** workflow builds Windows, macOS and Linux installers and attaches them, with `SHA256SUMS.txt`, to a **draft** GitHub release. Review it, then publish.
4. **Publish to the VPS:** copy every file of the release, including `latest*.yml`, into `/var/lib/eventkit/data/updates/`. This serves two purposes:
   - **Attendee download links.** The repository is private, so attendees can't download from GitHub. Link to `https://<your-server>/updates/<installer file>` instead.
   - **Auto-update.** Running apps pick up a newer version and install it on next quit. Publish the final version **before attendees start setting up**. A later update would be downloaded wherever the laptop is, including the venue.

```sh
pnpm --filter @eventkit/desktop dist:win     # NSIS one-click, per-user (no UAC)
pnpm --filter @eventkit/desktop dist:mac     # dmg + zip, arm64 and x64
pnpm --filter @eventkit/desktop dist:linux   # AppImage + deb
```

Output goes to `apps/desktop/release/`. Set `MAIN_VITE_API_BASE_URL` (https) and `MAIN_VITE_MANIFEST_PUBKEYS` first, in `apps/desktop/.env` or the environment.

**CI.**

- `.github/workflows/ci.yml` runs format, lint, typecheck, tests and build on Ubuntu, plus desktop tests on Windows and macOS.
- `.github/workflows/release.yml` builds all three platforms when a `v*` tag is pushed and attaches them to a draft GitHub release. The tag must match `apps/desktop/package.json`.
- Configure the repository variables `EVENTKIT_SERVER_URL` and `EVENTKIT_MANIFEST_PUBKEYS`, plus the signing secrets below.

**Auto-update** (electron-updater):

- The app checks `<server>/updates/` 30 s after start and then every 4 hours. It never checks during the offline phase.
- To publish an update, copy every file of a release, including `latest.yml`, `latest-mac.yml` and `latest-linux.yml`, into `DATA_DIR/updates/` on the server.
- Updates install on the next quit. Downloads are verified with the sha512 in the yml.
- The deb package updates through apt instead. AppImage, NSIS and the macOS zip self-update.

## Code signing and notarization

Unsigned builds work, but attendees will see scary warnings. Sign anything you hand out.

**Windows (SmartScreen).**

- Without Authenticode, SmartScreen shows "Windows protected your PC". Attendees must click _More info → Run anyway_.
- Sign with an OV or EV code-signing certificate. Set `WIN_CSC_LINK` (base64 `.pfx` or a path) and `WIN_CSC_KEY_PASSWORD`.
- EV certificates (or Azure Trusted Signing) build SmartScreen reputation immediately. OV certificates gain reputation over time and downloads.
- electron-updater verifies that each update is signed by the same publisher as the installed app.

**macOS (Gatekeeper).**

- Unsigned or unnotarized apps are blocked ("cannot be opened because the developer cannot be verified"). Attendees would have to right-click → Open, or allow the app in System Settings → Privacy & Security.
- Sign with a **Developer ID Application** certificate: `CSC_LINK` / `CSC_KEY_PASSWORD`, which the workflow maps from the `MAC_CSC_*` secrets.
- Notarize by setting `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD` and `APPLE_TEAM_ID`. electron-builder then notarizes and staples automatically.
- The hardened runtime is on (`build/entitlements.mac.plist`). macOS auto-update requires a signed app.

**Linux.** No OS-level signing is needed. Publish `SHA256SUMS.txt` (the release workflow writes it) so attendees can verify downloads.
