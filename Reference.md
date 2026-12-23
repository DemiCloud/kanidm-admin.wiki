# Reference

## Command line

```
kanidm-admin [flags]
```

| Flag | Description |
|---|---|
| `-c`, `--config FILE` | Configuration file (`KANIDM_ADMIN_CONFIG`) |
| `--token-file F` | Read the API token for the starting cluster from a file (`KANIDM_TOKEN_FILE`) |
| `--insecure` | Skip TLS certificate verification (testing only) |
| `--tui` | Use the terminal interface |
| `-V`, `--version` | Print the version |
| `-h`, `--help` | Print help |

## Configuration file

`kanidm-admin.toml` is read from beside the executable if present, otherwise from
your user configuration directory.

```toml
default = "home"   # cluster to connect to at start
user = "alice"     # username filled in at sign-in
cache = true       # keep me signed in

[gui]
theme = "dark"     # or "light", "high-contrast"; unset follows the desktop

[[cluster]]
name = "home"
url = "https://idm.example.com"
ca = "/path/to/ca.pem"                             # optional
nodes = ["idm1.example.com", "idm2.example.com"]   # optional
```

Saving from the application keeps the previous file as a `.bak` copy. Comments are
not preserved.

## Local state

| File | Contents |
|---|---|
| `window.json` | Window size, last tab, view options and columns |
| `sessions.bin` | Encrypted saved sessions |

| Installation | State directory |
|---|---|
| Portable | `state/` beside the executable |
| Linux | `$XDG_STATE_HOME/kanidm-admin` (default `~/.local/state/kanidm-admin`) |
| Windows | `%LOCALAPPDATA%\kanidm-admin` |
| Other | `kanidm-admin` in the user configuration directory |

## Built-in entries

Entries Kanidm ships with, such as `admin`, `idm_admin`, `anonymous` and the
`idm_*` groups, are hidden unless **View > Show built-in entries** is on. They are
recognised by their reserved UUID range, `00000000-0000-0000-0000-*`.
