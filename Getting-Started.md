# Getting started

Build with `make build`, then add a cluster to `kanidm-admin.toml` and run `build/kanidm-admin`.

    default = "main"
    user = "alice"
    cache = true

    [[cluster]]
    name = "main"
    url = "https://idm.example.com"
    ca = "ca.pem"

The file next to the executable wins (portable mode); otherwise it lives in the user config directory. `-c FILE` or `KANIDM_ADMIN_CONFIG` picks another file.

Clusters can also be added, edited and removed from the File menu. Saving there keeps the previous file as `.bak` and drops comments. Server addresses must be `https://`; the app refuses a config file with any other. `nodes` lists per-node URLs, tried when `url` cannot be reached; a bare host name gets `https://`. The Overview tab shows whether each node answers.

    nodes = ["idm1.example.com", "idm2.example.com"]

The app signs in with a dialog. Sessions are read-only until you re-authenticate for write mode, which the app asks for when a change needs it. With `cache = true` the session token is kept in `sessions.bin` in the state directory, keyed by cluster URL and encrypted with a key the operating system holds (DPAPI on Windows, the Secret Service, such as GNOME Keyring or KWallet, on Linux). Where there is no keyring (often WSL, SSH and headless machines, and macOS) the session is kept only until the app closes. The sign-in dialog says so. The unencrypted `tokens.json` of 0.1.x is deleted, so you sign in once after upgrading. When the server no longer accepts a session the app says it has expired, rather than asking for a first sign-in.

## Tabs

The Overview tab shows the server and its nodes, a clickable count tile for each kind of entry and who is signed in. On the other tabs, right-click a row or use the Edit menu to create, view or change entries. Double-click a cell (or press F2 or Enter) to edit it. Text is edited in the table: Enter, Tab or clicking elsewhere saves, Esc cancels. Changing a name asks for confirmation first, because it is the sign-in name. POSIX (both ways, after a confirmation; removing it needs `idm_admins` and a service account cannot lose it) and the login shell of a POSIX account are drop-downs; in the shell cell you can also type a path, and F4 or Alt+Down opens the list. Validity, the GID number of a POSIX entry and a client's name, display name and landing page are edited the same way. Greyed cells are read-only and do nothing when double-clicked. The member count is one of them: open the group and use its Members tab. "Managed by" (a group or an account) and a new member are picked from a drop-down that filters as you type and takes only what it lists; members are added one at a time. Add to Group takes several groups at once: each pick becomes a chip you can remove, and each addition can be undone on its own. Open on a group, in the right-click or Edit menu (in the tree, double-click it), shows the group in one dialog with tabs for its details, members, account policy and every attribute; Ctrl+Tab switches tabs. The Details and Policy tabs apply when you press Save, and members are added and removed at once. A read-only session can look at all of it. Open on a person or service account does the same, with these tabs: Details (names, email, legal name or manager, Valid from and Expires, each a switch with a date, and the POSIX switch; press Save); Groups (every group it is in, direct or inherited, which are privileged, and Add to Group); Credentials for a person (the kinds of credential, Generate Reset Link and Email Reset Link) or API tokens for a service account (also Generate Password); SSH keys; and All attributes. While the POSIX switch is on, a POSIX tab holds the GID number, the login shell and, for a person, the POSIX password (once POSIX is saved); a group has the same switch and tab, with the GID number. A date is picked from a calendar or typed as YYYY-MM-DD in these dialogs (text that is not a date is shown in red and not saved), and typed in table cells. Switching one off clears it. An unchanged day keeps its stored time. Save asks first before a rename, before clearing Valid from or Expires, and before enabling POSIX on a service account, which cannot be undone. Removing POSIX or a POSIX password asks too. For other kinds of entry, Details in the same menus lists the attributes. The Groups tab of the main window marks privileged groups. The Overview tab names accounts that have expired or expire within 30 days. The File, Edit, View and Help menus cover clusters, entries, tabs and refresh (F5). Edit > Undo (Ctrl+Z) reverses the changes made since the app started, newest first; it refuses if the entry has changed since. Passwords, secrets, tokens, reset links, POSIX settings and reviving a deleted entry cannot be undone.

| Tab | What it does |
|---|---|
| Users | People and service accounts: create, edit, validity, groups, credentials, SSH keys, POSIX, reset links (also as a QR code), API tokens, delete |
| Groups | Table or tree: create, edit, members, POSIX, account policy, delete |
| Clients | OAuth2: create, edit, redirect URLs, scope maps, secret, delete |
| Recycle bin | List and restore deleted entries |

## Search

The search box filters the current table by its visible columns, ignoring case. There is no regex.

| You type | Rows shown |
|---|---|
| `admin` | a field contains "admin" |
| `res-*` | a field starts with "res-" |
| `*-admin` | a field ends with "-admin" |
| `res-* admin` | both terms match, each in any field |
| `-access` | no field contains "access" |
| `"alice smith"` | a field contains the whole phrase |

## View options

| View menu | Default | What it does |
|---|---|---|
| Columns | | Choose the fields shown in the current table |
| Show service accounts | on | List service accounts on the Users tab |
| Show built-in entries | off | List the accounts and groups KanIDM ships with |
| Group tree | off | Show groups by membership |

## State

The window size, last tab, View choices and columns are saved in `window.json` in the state directory:

| Install | State directory |
|---|---|
| Portable (config beside the executable) | `state/` beside the executable |
| Linux | `$XDG_STATE_HOME/kanidm-admin` (default `~/.local/state/kanidm-admin`) |
| Windows | `%LOCALAPPDATA%\kanidm-admin` |
| Other | the user config directory's `kanidm-admin` |

## Built-in entries

KanIDM creates its own accounts and groups, with UUIDs in the reserved range `00000000-0000-0000-0000-*`. The app uses that range, not the name, to recognise them. Examples:

| Entry | Role |
|---|---|
| `admin` | Server configuration, schema and integrations |
| `idm_admin` | Manages people and groups |
| `anonymous` | The account for unauthenticated access |
| `system_admins`, `domain_admins` | Administer the server and the domain |
| `idm_*` groups | Delegated permissions, such as `idm_admins`, `idm_all_persons`, `idm_all_accounts` |

Hiding them changes only the lists and counts, not the server.

Help > Connection status shows the server version, session access and expiry, the certificate check, and each node's reachability.

The Overview tab's Server card shows the certificate of the cluster URL: whether it verified (against the system roots or the cluster's CA file), the names it is for, its issuer and when it expires.

Use `--tui` for the terminal. `--token-file FILE` (or `KANIDM_TOKEN_FILE`) supplies a service-account API token instead of signing in.
