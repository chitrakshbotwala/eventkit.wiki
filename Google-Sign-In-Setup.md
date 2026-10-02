# Google Sign-In Setup

1. Go to [Google Cloud console](https://console.cloud.google.com/) and create a project, for example "EventKit".
2. **OAuth consent screen** (Google Auth Platform → Branding / Audience):
   - Set the app name and support email. User type: **External**.
   - **Authorized domains:** add your registered domain, e.g. `example.org` for `event.example.org`. Google only accepts redirect URIs on authorized domains.
   - Scopes are only `openid`, `email` and `profile`. These are non-sensitive, so Google does not need to review the app.
   - **Publish the app** ("In production"). While it is in "Testing", only the test users you list can sign in.
3. **Credentials** → Create OAuth client ID → **Web application**:
   - Authorized redirect URI: `https://event.example.org/auth/google/callback`. Admin → Settings → Attendee sign-in shows the exact value.
   - Authorized JavaScript origin: `https://event.example.org`.
4. Put the client ID and secret in the server `.env` as `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, then restart the server.

For local development you can add `http://localhost:8080/auth/google/callback` as a second redirect URI on the same client. Or leave `GOOGLE_CLIENT_ID` empty to use the built-in development page; it is refused in production.

## Why Google, and how it stays safe

- Attendees prove they own their RSVP email by signing in with that Google account. No email is sent and no codes are read out.
- The desktop app opens the **system browser** (never an embedded window), so attendees type their password only on Google's own page.
- The **client secret stays on the server**. The installer contains nothing secret.
- The server hands the app a one-time code over `127.0.0.1`. The code expires after 2 minutes, works once, and is useless without the app's PKCE verifier.

The sequence diagram is in [[How It Works]].

## Checklist

- [ ] OAuth consent screen is **In production**, not Testing.
- [ ] The redirect URI matches Admin → Settings → Attendee sign-in **exactly**: scheme, host, no trailing slash.
- [ ] `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are set, and the server has been restarted.
- [ ] Admin → Settings → Attendee sign-in shows **Google**, not "development page".
- [ ] A test sign-in with an RSVP'd account works, and an account that is not on the list is refused.
