# Organizer Runbook

## Two weeks before

1. Deploy the server ([Deploying the Server](Deploying-the-Server)) and set up [Google sign-in](Google-Sign-In-Setup). Check Admin → Settings → Attendee sign-in: it should say "Google".
2. Settings → Toolchain:
   - pin the Flutter version you will teach;
   - set the minimum free disk space;
   - set the minimum app version.
   - Turn the NDK on together with the Gradle warm-up if attendees must build APKs offline.
3. Settings → Manifest: upload the starter project zip, then **Refresh manifest**. It must show "signed, resolved", not "placeholder".
4. Build and sign the installers with the release workflow. Copy the release files into `DATA_DIR/updates/`. Publish download links (for example on the event page).
5. **Run a real setup on a fresh VM or laptop for each OS** (Windows 11, macOS on Apple Silicon, Ubuntu LTS). It must reach "Ready". Simulate mode does not exercise the real installers.
6. Import the RSVP CSV (Attendees → Import). Any export with an email column works, plus optionally a name column or first/last name columns. Tell attendees to sign in with the Google account of the email they RSVP'd with.
7. Create volunteer accounts (Settings → Admin users) and turn on 2FA for every superadmin.

## The day before

1. Optional LAN mirror. Run `pnpm --filter @eventkit/server mirror:sync`, then set **LAN mirror URL** to `http://<server-lan-ip>:8080/mirror`. Clients try the mirror first and fall back to upstream. Every file is still SHA-256-verified.
2. Phase 2 control: set the window, time zone, mode (strict or lenient), grace period and heartbeat. Attendee apps pick up the schedule every minute while online.
3. Check the door devices. Open `/scanner` on each phone or laptop and test the camera, the handheld scanner and manual lookup.

## At the door

- Attendees open EventKit → **Profile & QR** and show the code. It rotates every minute, so screenshots stop working.
- A scan shows ✓ checked in, ↺ already checked in (no double counting), ✗ not ready, or expired/invalid.
- A superadmin can do a manual check-in from the scanner's manual lookup. It requires a reason and is audit-logged. Volunteers can look people up but cannot check them in manually.

## Setup help desk

- "Not on the RSVP list" at sign-in means the attendee's Google email differs from their RSVP email. Edit their email in Attendees to the Google one, then have them click **Continue with Google** again.
- Overview shows who is installing or needs repair. The attendee drawer shows their per-component progress and errors.
- On the laptop: Setup → "Show live log" and "Copy diagnostics". Setup resumes after network drops and app restarts, so clicking **Retry** is usually enough.
- Common fixes:
  - low disk: free space and retry;
  - corporate proxy: the app uses system proxy settings;
  - macOS: approve the Xcode Command Line Tools prompt;
  - Linux: enter the password in the single `pkexec` prompt.

## Offline phase (phase 2)

1. About 5 minutes before the start, apps do a final sync and tell attendees "safe to disconnect".
2. Watch **Monitoring**:
   - laptops still online after the grace period appear as violations within seconds;
   - laptops that quit the app show a monitoring gap once their log arrives.
3. Use **Start now** or **End now** to adjust the window live. Clients pick up the change within a minute.
4. After the phase, ask everyone to reconnect. Logs upload automatically. The status settles from "unverified" to its final value once a verified log covers the whole window.
5. Export: Monitoring → CSV/XLSX, and Attendance → CSV/XLSX (name, email, time, method, scanner).

## After the event

- Export attendance and monitoring, then archive the database (`deploy/backup.sh`).
- Rotate the manifest key if it might have leaked. Print a new pair with `node scripts/gen-keys.mjs --print` and ship a build that trusts both public keys. Then switch the server to the new private key, and drop the old public key from later builds.

## LAN mirror

Venue Wi-Fi rarely survives 100 people downloading Android SDKs at once. The server can mirror every artifact:

```sh
pnpm --filter @eventkit/server mirror:sync   # downloads and verifies each artifact into DATA_DIR/mirror
```

Then set Admin → Settings → **LAN mirror URL** to `http://<lan-ip>:8080/mirror` (or point it at nginx serving the same directory). The manifest stays signed, and each file keeps its upstream SHA-256, so the mirror cannot substitute binaries. Plain HTTP on the LAN is fine. Clients try the mirror first and fall back to the upstream URL.
