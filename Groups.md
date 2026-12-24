# Groups

The **Groups** tab shows a list, or a tree with **View > Group tree**. Privileged
groups are marked.

## Group dialog

Double-click a group, or choose **Open**.

| Tab | Contents |
|---|---|
| Details | Name, description, email, *Managed by* and POSIX |
| Members | Add and remove members |
| Policy | Account policy for the group's members |
| POSIX | Shown when POSIX is on |
| All attributes | The full entry |

**Details** and **Policy** apply when you choose **Save**. Member changes apply
immediately. Changing the name asks you to confirm first.

## Account policy

| Setting | Meaning |
|---|---|
| Session expiry | Lifetime of a sign-in session, in seconds |
| Write mode expiry | How long write access lasts, in seconds |
| Password min length | Shortest password allowed |
| Minimum credential | `any`, `mfa`, `passkey` or `attested_passkey` |
| Search result limit | Most entries one search may return |
| Search filter test limit | Most entries the server may test while filtering a search |
| Primary password fallback | Whether Unix and LDAP password sign-in may use the main password when no POSIX password is set |

**Set CA list** takes a JSON file, such as one made with `fido-mds-tool`, that
names the makers whose security keys may be used. **Clear CA list** removes it.
The server does not let the list be read back, so neither can be undone.

Raising the minimum credential to `passkey` also prevents affected accounts from
signing in to kanidm-admin on Linux unless they have a FIDO2 USB security key
(see [Sign in](Getting-Started#sign-in)).

## POSIX

Turning POSIX on gives the group a GID number. Removing it deletes that number,
and Undo cannot restore it.
