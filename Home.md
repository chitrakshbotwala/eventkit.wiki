# EventKit

EventKit runs a hands-on Flutter workshop from start to finish:

- **Desktop app** for attendees: sign in with Google, then a single click installs and verifies the whole Flutter toolchain. It shows a rotating attendance QR code once the laptop is ready, and records connectivity during the offline phase in a tamper-evident log.
- **Server** (on a small VPS): the RSVP list, the signed install manifest, the readiness gate, check-ins and offline-phase verdicts.
- **Admin site** (served by the server): live overview, attendees, door scanner, attendance export, phase-2 control, monitoring and settings.

## Start here

| I want to… | Read |
| --- | --- |
| Understand the whole system | [[How It Works]] |
| Help attendees on the day | [[Attendee Guide]] and [[Troubleshooting]] |
| Run the event | [[Organizer Runbook]] |
| Put the server on a VPS | [[Deploying the Server]] and [[Google Sign-In Setup]] |
| Ship the desktop installers | [[Building Installers and Updates]] |
| Configure environment variables | [[Configuration Reference]] |
| Review security | [[Security Model]] |
| Work on the code | [[Development]] and [[Branches and Repository Layout]] |

## The two deployables

| What | Branch | How it ships |
| --- | --- | --- |
| Server + admin site | [`server`](https://github.com/chitrakshbotwala/eventkit/tree/server) | `git clone -b server` on the VPS, then `deploy/update.sh` |
| Desktop app | built from [`main`](https://github.com/chitrakshbotwala/eventkit/tree/main) | Actions → **Release desktop app** builds, tests and publishes the installers to [Releases](https://github.com/chitrakshbotwala/eventkit/releases/latest) |

Both are generated automatically from [`main`](https://github.com/chitrakshbotwala/eventkit/tree/main), where all development happens.
