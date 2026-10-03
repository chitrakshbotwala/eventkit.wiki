# Security Model

- **Electron hardening.**
  - Renderer: `contextIsolation`, `sandbox` and no `nodeIntegration`, with a strict CSP injected at build time.
  - Navigation, new windows, webviews and permission requests are all denied.
  - Every IPC call checks that it comes from the app's own window and page and validates its payload with Zod.
  - Packaged binaries ship with Electron fuses that disable `RunAsNode`, `NODE_OPTIONS` and `--inspect`, and enforce asar integrity.
- **Transport.** All API traffic is HTTPS. The desktop app uses Chromium's network stack (`net.fetch`), so system proxies and certificates work.
- **Manifest integrity.**
  - The server signs the manifest with Ed25519 over canonical JSON. The app ships the public key(s) and rejects unsigned, tampered or expired manifests.
  - Every downloaded artifact is verified against its SHA-256 before it is used. This is why the LAN mirror may be plain HTTP.
- **Least privilege.**
  - Windows installs are per-user, with no UAC. That covers Git `/CURRENTUSER`, the user installer of VS Code and per-user Chrome.
  - Linux asks for `pkexec` once, for a constant script.
  - macOS needs admin only for Rosetta on Apple Silicon and the Xcode CLT prompt.
  - Child processes are spawned without a shell. Windows `.bat` shims go through `cmd.exe` with metacharacter-checked arguments.
- **Attendee sign-in** follows OAuth 2.0 for native apps (RFC 8252):
  - The app opens the system browser, never an embedded webview. The Google client secret stays on the server.
  - Google's verified email is matched against the RSVP list.
  - The server hands the app a one-time code over a `127.0.0.1` loopback redirect. The code lives for 2 minutes, works once, and is bound to a PKCE verifier that never leaves the app, so an intercepted code is useless.
  - No email is ever sent.
- **Secrets.**
  - Session tokens and sign-in codes are stored only as hashes.
  - The desktop session, device key and QR secret are encrypted with the OS keychain (`safeStorage`): DPAPI on Windows, Keychain on macOS, and on Linux the Secret Service (gnome-keyring, KeePassXC) or KWallet. The app asks for the Secret Service explicitly when one is running on a window manager Chromium doesn't recognise, such as Hyprland (Omarchy), sway or i3. A Linux session with no keyring service at all still signs in: secrets are then encrypted with AES-256-GCM under a random key in `secret.key`, and both files are readable only by their owner (0600). The app log says which applies.
  - Logs redact tokens, codes and keys.
- **Admin.**
  - argon2id passwords, optional TOTP 2FA, httpOnly SameSite=Strict cookies, and an Origin check on every mutation.
  - Roles are superadmin and volunteer, with volunteers limited to the scanner. Everything is written to an audit log.

## Client-side attestation cannot be fully trusted

The desktop app runs on hardware the attendee controls. The readiness report and the connectivity log are made **tamper-evident**: they are HMAC-signed with a per-device key, hash-chained, cross-checked against copies sent live, and checked against the server clock. They are **not tamper-proof**. A determined attendee could:

- extract the device key from their own keychain;
- run a modified app;
- or hide connectivity through another device or a VM.

What the system gives you:

- honest laptops produce strong evidence;
- casual cheating (quitting the app, editing or deleting log lines, changing the clock) is detected and flagged;
- every result is explainable from the raw log.

Treat "compliant" as "no evidence of a violation", not as proof. Use the monitoring view to decide whom to talk to, not to disqualify people automatically.
