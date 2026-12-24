# Getting started

## Add a server

Choose **Settings > Edit clusters…**, then **Add Cluster**. A *cluster* is one Kanidm deployment.

| Field | Purpose |
|---|---|
| Name | Label shown in the Connect menu |
| URL | Address of the server, for example `https://idm.example.com`. HTTPS is required, and redirects are not followed: enter the final address |
| Nodes | Optional. Individual nodes, one chip each, whose reachability the Overview reports |
| CA file | Optional. PEM certificate of a private certificate authority |

**File** connects and disconnects. **Settings > Edit clusters…** lists the
clusters, to add, edit (also double-click or Enter) and remove them. The list
shows each node by its short name. To edit
the file by hand, see [Reference](Reference#configuration-file).

**File > Sign in** signs in to the connected cluster. **File > Sign out** ends your sessions on the server and forgets the saved sign-in.
**Disconnect** keeps it, so reconnecting does not ask again.

## Settings

**Settings > Settings…** holds what applies whatever the cluster.

| Field | Purpose |
|---|---|
| Theme | System (default), which follows the desktop, Dark, Light or High Contrast |
| Connect at start | Cluster opened with the application. Automatic opens the only one, if there is just one |
| Sign in as | Optional. Username filled in at sign-in |
| Keep me signed in | Save the session between runs |

## Sign in

Enter your username and password. If your account uses a one-time code, enter
the current code or a backup code.

To sign in with a passkey or security key, enter your username and choose
**Sign in with passkey**. The server URL you configured must match the server's
`origin` setting.

- **Windows:** follow the Windows prompt.
- **Linux** (not in v0.4.0): plug in one FIDO2 USB security key, enter its PIN
  when asked and touch it. This needs the FIDO udev rules (systemd 252 or later,
  or `libfido2`). Phones and password-manager passkeys do not work on Linux.
  Linux support has not been tested with a real security key.
- **macOS:** not supported.

Alternatively, supply the API token of a service account with `--token-file` or
`KANIDM_TOKEN_FILE`. The token is sent only to the cluster that connects at start,
or the first one you connect to if none does.

## Write mode

Kanidm sessions are read-only until you authenticate again. kanidm-admin asks for
your credentials the first time a change needs write access, then carries on with
that change.

What you can change depends on your account's group membership, as it does with
any Kanidm client.

## Saved sessions

With **Keep me signed in**, the read-only session is stored encrypted, using a key
held by the operating system:

| Platform | Key storage |
|---|---|
| Windows | Data Protection API (DPAPI) |
| Linux | Secret Service keyring |
| macOS | Login keychain (from v0.7.1) |

Write-mode sessions are never saved, including sessions that have write access
from the moment you sign in (such as `idm_admin` with a server-generated
password); the application says so when you sign in. Where no keyring is available, as is common
under WSL, over SSH and on headless systems, you stay signed in only
until the application closes. The application tells you when this applies.

A minute before a session expires, a system notification says so (an in-app
message in the terminal and where notifications are unavailable). Clicking the
notification lets you sign in again, which starts a new session.

An expired session is reported as such, and you are asked to sign in again.

> **Upgrading from 0.1.x:** the old unencrypted `tokens.json` is deleted, so you
> need to sign in once.

See [Security](Security) for how credentials are handled.

## Check the connection

**Help > Connection status** shows the server version, your access level and
session expiry, the certificate check and the reachability of each node.
