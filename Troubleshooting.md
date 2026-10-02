# Troubleshooting

## Sign-in

| Symptom | Cause and fix |
| --- | --- |
| "x@… is not on the RSVP list" | Their Google email differs from the RSVP email. In Admin → Attendees, edit the attendee's email to the Google one, then retry. |
| Google says "Access blocked: app has not completed verification" or "not a test user" | The OAuth consent screen is still in **Testing**. Publish it ("In production"). |
| Google says `redirect_uri_mismatch` | The redirect URI on the OAuth client must exactly match Admin → Settings → Attendee sign-in. |
| Browser shows "This sign-in link has expired" | The tab was reused or is more than 10 minutes old. Click **Continue with Google** again in the app. |
| Browser shows "Signed in" but the app keeps waiting | A firewall or antivirus is blocking `127.0.0.1`. Click **Cancel**, then try again. Allow EventKit in the firewall if asked. |
| App shows "Sign-in timed out" | The browser step wasn't finished within 10 minutes. Try again. |
| Development page instead of Google | `GOOGLE_CLIENT_ID` isn't set on the server. Production refuses to start without it. |

## Installing EventKit

| Symptom | Fix |
| --- | --- |
| Windows: "Windows protected your PC" | Unsigned build: click *More info → Run anyway*. Sign releases to avoid this (see [[Building Installers and Updates]]). |
| macOS: "cannot be opened because the developer cannot be verified" | Unsigned or unnotarized build: right-click → Open, or System Settings → Privacy & Security → Open anyway. |
| Linux AppImage doesn't start | `chmod +x` it. On Ubuntu 24.04+, install `libfuse2t64`, or use the `.deb`. |

## Toolchain setup

| Symptom | Fix |
| --- | --- |
| "Development manifest… only simulate mode can install" | The server's manifest isn't resolved. Admin → Settings → Manifest → **Refresh manifest**. |
| Download fails with a hash mismatch | An upstream file changed, often Chrome. Refresh the manifest (organizers), then the attendee clicks **Retry**. |
| Stuck or failed component | Setup → **Show live log**, then **Retry**. Setup resumes, so a retry rarely re-downloads. |
| Low disk | Free space (Settings → Toolchain shows the minimum), then retry. |
| Corporate proxy | EventKit uses the system proxy settings, so set the proxy in the OS. |
| macOS prompt for Command Line Tools | Click Install and wait. Setup continues afterwards. |
| Linux password prompt | The single `pkexec` prompt installs system packages; enter your password once. |

Help-desk tip: Admin → Attendees → open the attendee to see per-component progress and errors from their laptop.

## Door check-in

| Scan result | Meaning |
| --- | --- |
| ✓ checked in | Done |
| ↺ already checked in | They were scanned before, so there's no double count |
| ✗ not ready | Setup wasn't finished at home, and it can't be finished at the venue. A superadmin can check them in manually with a reason |
| expired | The QR is older than about 2 minutes, probably a screenshot. Ask for the live app |
| invalid | Not an EventKit code, or tampered |

## Offline phase

| Status in Monitoring | What to do |
| --- | --- |
| **unverified** | Normal until the laptop reconnects after the phase and uploads its log |
| **monitoring gap** | The app wasn't running for a minute or more (quit, crash, sleep). Talk to the attendee |
| **violation** | The internet was reachable after the grace period. Check the timeline |
| **tampered** | The log's hash chain or signature is broken, or it disagrees with what was sent live |
| **warning** | Strict mode: Wi-Fi was on without internet, or the clock was changed |

Server logs: `journalctl -u eventkit -f` on the VPS. Desktop logs: Settings → **Open log folder** in the app.
