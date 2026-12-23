# Installation

kanidm-admin is a single executable with no installer.

## Release binaries

The [releases page](https://github.com/DemiCloud/kanidm-admin/releases) provides:

| File | Contents |
|---|---|
| `kanidm-admin_linux_amd64` | Linux binary |
| `kanidm-admin_windows_amd64.exe` | Windows binary |
| `*.cdx.json` | CycloneDX software bill of materials for each binary |
| `checksums.txt` | SHA-256 checksums |

Verify a download before running it:

```sh
sha256sum --check --ignore-missing checksums.txt
```

On Linux, make the file executable with `chmod +x`.

## Building from source

Go 1.26 or later is required. No C compiler is needed.

```sh
git clone https://github.com/DemiCloud/kanidm-admin
cd kanidm-admin
make build      # build/kanidm-admin
make windows    # build/kanidm-admin.exe
```

## Portable use

A configuration file placed next to the executable takes precedence over the one
in your user directory, and local state is then kept beside it. See
[Reference](Reference).
