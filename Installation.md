# Installation

kanidm-admin is a single executable with no installer. On macOS it comes wrapped
in an app bundle.

## Release binaries

The [releases page](https://github.com/DemiCloud/kanidm-admin/releases) provides:

| File | Contents |
|---|---|
| `kanidm-admin_linux_amd64` | Linux binary |
| `kanidm-admin_windows_amd64.exe` | Windows binary |
| `kanidm-admin_darwin_arm64.zip` | macOS app, Apple silicon |
| `kanidm-admin_darwin_amd64.zip` | macOS app, Intel |
| `*.cdx.json` | CycloneDX software bill of materials for each binary |
| `checksums.txt` | SHA-256 checksums |

Verify a download before running it:

```sh
sha256sum --check --ignore-missing checksums.txt
```

On Linux, make the file executable with `chmod +x`.

## macOS

The macOS builds start with the release after v0.6.1 and need macOS 12 or later.
Unzip the download and move `kanidm-admin.app` where you like. The app is not
signed with a developer certificate or notarised, so macOS blocks a downloaded
copy until you allow it in **System Settings > Privacy & Security**.

Sign-ins are not saved and passkeys and security keys do not work. The builds
have not been tried on a Mac by hand.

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
[Reference](Reference). On macOS, keep the configuration in your user directory:
the folder next to the program is inside the app bundle.
