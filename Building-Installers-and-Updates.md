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

1. GitHub → **Actions** → **Release desktop app** → **Run workflow** on `main`. Leave the version empty to release the version in `apps/desktop/package.json`, or enter a new one (for example `0.2.0`).
2. The workflow sets the version if you entered one, builds every installer, installs and launches each one (Linux under both Wayland and X11, and on Ubuntu, Debian, Fedora and Arch), then publishes the GitHub Release, tagged `v<version>`, with download notes and `SHA256SUMS.txt`.
3. Attendees download from `https://github.com/chitrakshbotwala/eventkit/releases/latest`, and installed apps update themselves from the same releases. Publish the final version **before attendees start setting up**: a later update would be downloaded wherever the laptop is, including the venue.

Tick **Test build only** for a build that publishes nothing, or use a version like `0.3.0-rc.1` for a pre-release that apps don't update to.

Attendees download EventKit from this repository's GitHub Releases. Give them `https://github.com/<owner>/<repo>/releases/latest`: it always shows the newest release, with a download table per operating system and install instructions.

**To release:** GitHub → Actions → **Release desktop app** → **Run workflow** (branch `main`). Leave the version empty to release the version in `apps/desktop/package.json`, or enter a new one such as `0.2.0`. The workflow:

1. sets `apps/desktop/package.json` to the new version on `main`, if you entered one;
2. builds every installer, with the server URL and manifest key from the repository variables `EVENTKIT_SERVER_URL` and `EVENTKIT_MANIFEST_PUBKEYS` built in;
3. installs and launches each one (see launch tests below). Any failure stops the release, and nothing is tagged;
4. publishes the release, tagged `v<version>`, with the download notes from `.github/release-notes.md` and `SHA256SUMS.txt`.

A version can be released once. To ship a fix, run it again with the next version (`0.1.1`).

Other ways to run it:

- **Tick "Test build only":** everything is built and launch-tested and the installers are attached to the run as artifacts, but nothing is published.
- **Push a tag** `vX.Y.Z` that matches `apps/desktop/package.json`: releases that commit.
- **A version with a suffix**, such as `0.3.0-rc.1`: a pre-release. It is not marked "Latest" and installed apps don't update to it, so use it to try a build before attendees get it.

| File                             | For                                                 | Updates itself              |
| -------------------------------- | --------------------------------------------------- | --------------------------- |
| `EventKit-Setup-<v>-x64.exe`     | Windows 10 and 11 (Windows on Arm runs it emulated) | yes                         |
| `EventKit-<v>-arm64.dmg`         | Macs with Apple silicon                             | only if Developer ID signed |
| `EventKit-<v>-x64.dmg`           | Intel Macs                                          | only if Developer ID signed |
| `EventKit-<v>-amd64.deb`         | Debian, Ubuntu, Mint, Pop!\_OS                      | yes (asks for the password) |
| `EventKit-<v>-x86_64.rpm`        | Fedora, RHEL, openSUSE                              | yes (asks for the password) |
| `EventKit-<v>-x86_64.pkg.tar.xz` | Arch, Manjaro, EndeavourOS (`pacman -U`)            | yes (asks for the password) |
| `EventKit-<v>-x86_64.AppImage`   | any other Linux                                     | yes                         |

The `.zip`, `.blockmap` and `latest*.yml` files in a release are for auto-update.

**Wayland and X11.** One Linux build runs on both. Electron uses Wayland natively when the session provides it, and X11 (or XWayland) otherwise. The window is tied to its desktop entry through the app id `eventkit` (`desktopName` in `apps/desktop/package.json`, `StartupWMClass` in the package), so docks show the right icon and name on both. On GNOME the tray icon needs the AppIndicator extension. Without it, launching EventKit again brings the window back.

**AppImage needs FUSE 2** (`libfuse2`, or `fuse2` on Arch), which some distros no longer install by default. If it says "AppImages require FUSE", install that or use the distro's package. **On Ubuntu 24.04 and later**, Ubuntu also blocks the unprivileged user namespaces that Chromium's sandbox uses, so the AppImage fails to start there. The `.deb` installs the sandbox helper properly, so tell Ubuntu users to use the `.deb`.

**Launch tests.** With `EVENTKIT_SMOKE_TEST=<file>`, a packaged build opens its window on a throwaway profile, makes one IPC round trip from the page, writes the result to the file and quits. `scripts/smoke-test.sh` wraps this. The release workflow runs it on:

- the Windows exe, after a silent install;
- the app inside the arm64 dmg;
- the AppImage, under Xvfb (X11) and under headless Weston (Wayland);
- the `.deb` on Ubuntu 24.04 and Debian 12, the `.rpm` on Fedora and the pacman package on Arch. Each is installed with the distro's package manager on a minimal image, which also checks that the declared dependencies are enough to run Electron.

**Auto-update** (electron-updater):

- Installed apps check this repository's releases 30 s after start and then every 4 hours, never during the offline phase. A newer version downloads in the background and is verified against the sha512 in `latest*.yml`.
- Once it has downloaded, a bar at the top of every screen (the sign-in screen too) says **EventKit x.y.z is ready to install** with a **Restart to update** button, and a notification says the same. It also installs by itself the next time EventKit quits. Settings → About shows the update status and has **Check for updates**.
- The Windows installer, the AppImage and the `.deb`, `.rpm` and pacman packages all update this way. The Linux packages ask for the administrator password (pkexec) to install.
- macOS installs only updates signed with the same Developer ID, so unsigned Mac builds show **Download** instead, which opens the release page.
- Publishing a release therefore updates every attendee's app. Publish the final version **before** attendees start setting up (see the runbook).
- A build made outside the release workflow (without `MAIN_VITE_UPDATE_REPO`) checks `<server>/updates/` instead. Copy a release's files, including `latest*.yml`, into `DATA_DIR/updates/` to serve them there.

**Local builds:**

```sh
pnpm --filter @eventkit/desktop dist:win     # NSIS one-click, per-user (no UAC)
pnpm --filter @eventkit/desktop dist:mac     # dmg + zip, arm64 and x64
pnpm --filter @eventkit/desktop dist:linux   # AppImage, deb, rpm, pacman (needs rpm and bsdtar)
```

Output goes to `apps/desktop/release/`. Set `MAIN_VITE_API_BASE_URL` (https) and `MAIN_VITE_MANIFEST_PUBKEYS` first, in `apps/desktop/.env` or the environment.

**CI.** `.github/workflows/ci.yml` runs format, lint, typecheck, tests and build on Ubuntu, plus desktop tests on Windows and macOS, on every push to `main` and every pull request.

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
