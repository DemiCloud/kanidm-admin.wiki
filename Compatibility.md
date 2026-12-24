# Compatibility

Tested on 2026-12-23 against the published `kanidm/server` images (Linux,
amd64), with the source after release v0.6.0.

| Kanidm server | Result | Notes |
|---|---|---|
| 1.13.0-dev | Pass | Development image, not a release |
| 1.12.4 | Pass | |
| 1.11.2 | Pass | |
| 1.10.5 | Pass | |
| 1.9.4 | Pass | Denied names are shown read only, though this server accepts changes |
| 1.8.6 | Pass, one gap | **Ask users for consent** on an OAuth2 client does not exist; changing it shows an error |

Releases before 1.8 have not been tested.

## What is tested

Each release runs as a throwaway server with an empty database, on the loopback
interface.

- Reading and writing users, service accounts, groups, POSIX settings, SSH keys,
  credential reset links, API tokens, RADIUS secrets and account policy.
- OAuth2 clients: redirect URLs, scope and claim maps, images, secrets and
  settings.
- Recycle bin, password badlist, denied names and sync accounts.
- Sign-in with password and one-time or backup code, and with a passkey (a
  software authenticator, not hardware). A signed-out session is rejected.
- Domain settings, where the release has them.
- Undo.

These tests call the client and application code. They do not drive the window
or the terminal interface, and they run a single server, not a replicated
cluster.

## Running the tests

```sh
make compat                     # the releases above except the development image
make compat VERSIONS="1.12.4"   # chosen releases
```

Linux with unprivileged user namespaces is needed, not Docker.
