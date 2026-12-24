# Security

How kanidm-admin handles credentials.

## TLS

- Server URLs must be `https://`, with TLS 1.2 or later.
- Certificates are always verified, against the system store or the cluster's
  **CA file**.
- Only the `--insecure` flag turns verification off. No configuration setting or
  environment variable does. A warning stays on screen while it is in use.
- Redirects are not followed, so a password or token is not sent on to another
  address.

## Where credentials live

- Passwords and one-time codes are never saved.
- The configuration file holds no secrets.
- Sessions stay in memory unless **Keep me signed in** is on. They are then
  stored encrypted with AES-256-GCM, under a key held by the operating system:
  DPAPI on Windows, the Secret Service keyring on Linux, the login keychain on
  macOS. Without one, nothing is written. On macOS the key is read through
  `/usr/bin/security`, so other programs run by your user can read it too.
- Write-mode sessions are never saved.
- An API token given with `--token-file` or `KANIDM_TOKEN_FILE` is read, never
  copied, and sent to one cluster only. Protect the file yourself.

## Signing out

**File > Sign out** ends your sessions for the cluster on the server, including
the read-only one behind write mode, forgets the saved sign-in and drops that
cluster's undo history. It tells you if the server or the keyring refused.

**File > Disconnect** and closing the application do not end sessions.

## Logs and undo

- The application writes no log file and no crash report.
- Undo history is held in memory only. It never includes passwords, client or
  RADIUS secrets, API or sync tokens, or reset links.

## Limits

- Secrets are not wiped from memory after use: Go does not offer a reliable way.
- A secret you copy stays on the clipboard until something replaces it.
- Encrypted sessions do not protect against malware running as your own user.

The compatibility tests check against a real server that a signed-out session
is rejected. See [Compatibility](Compatibility).
