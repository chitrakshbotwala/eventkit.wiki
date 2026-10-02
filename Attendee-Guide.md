# Attendee Guide

Written for attendees, and for the volunteers who help them.

## Before the event: set up at home

**Do all of this at home, before the "Ready by" date in your event email.** Nothing can be downloaded at the venue. Setup downloads several GB, so use a good home connection and allow an hour or more.

1. **Install EventKit.** Download it from [Releases](https://github.com/chitrakshbotwala/eventkit/releases/latest) (or the link the organizers sent) and pick your computer in the table: Windows `.exe`, Mac `.dmg` (Apple silicon or Intel), or for Linux the `.deb` (Ubuntu, Debian), `.rpm` (Fedora), `.pkg.tar.xz` (Arch) or `.AppImage` (anything else). The release page explains the one-time security prompts.
   - **Windows:** run `EventKit-Setup-x.y.z-x64.exe`. It installs for your user only, so no admin password is needed. If SmartScreen says "Windows protected your PC", click *More info → Run anyway*. That only happens with unsigned builds.
   - **macOS:** open the `.dmg` (Apple Silicon `arm64` or Intel `x64`) and drag EventKit to Applications.
   - **Linux:** use the `.AppImage` (`chmod +x`, then run it) or the `.deb` (`sudo apt install ./EventKit-*.deb`).
2. **Sign in.** Click **Continue with Google** and pick the Google account with the **same email you RSVP'd with**. Your browser opens Google's normal sign-in page; EventKit never sees your password. When the browser says "Signed in", go back to EventKit.
3. **Click "Set up my laptop".** Keep the laptop plugged in and online. Setup installs:
   - Git
   - the Flutter SDK
   - Java 17
   - the Android SDK
   - Chrome
   - VS Code with the Flutter extensions
   - Flutter DevTools
   - a starter project, its packages and the Android build cache

   You can close the window, because setup continues in the tray and resumes if the network drops.
4. **Ready.** When every item shows ✓, the **Profile & QR** tab shows your attendance code. If you see "needs repair" later, click **Repair setup** (Profile & QR) while you're still at home.

Bring the laptop and its charger. You don't need internet at the venue to show your code.

## At the door

Open EventKit → **Profile & QR** and show the code to the volunteer. It works offline and changes every minute, so a screenshot won't work. Once you're scanned, the app shows **You are checked in**.

## The offline phase

- A few minutes before it starts, EventKit says **safe to disconnect**. Turn off Wi-Fi, unplug Ethernet and don't tether to your phone.
- **Keep EventKit running.** It lives in the system tray. Quitting it is recorded as a monitoring gap.
- Everything you need is already installed: Flutter, the packages for the starter project and VS Code.
- When the phase ends, reconnect. EventKit uploads its log by itself; the **Offline phase** tab shows "Up to date" when it's done.

## What EventKit records

- **Setup:** which tools were installed and whether `flutter doctor` passed.
- **Offline phase:** when your laptop had a network connection and whether the internet was reachable. Websites, traffic contents and files are **not** recorded.
- **Check-in:** when you were scanned, and by which volunteer.

## Common problems

See [[Troubleshooting]]. The most common one: **"… is not on the RSVP list"** means your Google account's email differs from your RSVP email. Ask the help desk to update your RSVP email, or sign in with the other Google account.
