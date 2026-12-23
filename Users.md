# Users and service accounts

The **Users** tab lists people and service accounts.

## Create an account

| Type | Required |
|---|---|
| Person | Name and display name |
| Service account | Name, display name and *Managed by* (a group or an account) |

## Account dialog

Double-click a row, or choose **Open**. A read-only session can view everything.

| Tab | Contents |
|---|---|
| Details | Names, email, legal name (people) or *Managed by* (service accounts), validity dates and POSIX |
| Groups | Direct and inherited membership, with privileged groups marked |
| Credentials | People: credential types and reset links |
| API tokens | Service accounts: tokens and password generation |
| SSH keys | Public keys on the account |
| POSIX | Shown when POSIX is on: GID, login shell and, for people, the POSIX password |
| All attributes | The full entry |

Changes on **Details** take effect when you choose **Save**. You are asked to
confirm a rename (the name is used to sign in) and the removal of a validity date.

## Validity period

*Valid from* and *Expires* limit when an account can sign in. Pick a date from the
calendar or type it as `YYYY-MM-DD`. Switching a date off removes the limit.

## Group membership

On the **Groups** tab, **Add to Group** adds the account to one or several groups
at once. Each addition can be undone on its own.

## Credentials

For a person, **Generate Reset Link** creates a link, also shown as a QR code,
with which they set their own credentials. **Email Reset Link** has the server
send it.

Treat a reset link like a password: anyone who has it can set the account's
credentials until it expires.

## API tokens

For a service account, create a token with a label, an optional expiry date and,
if needed, write access. The token is shown once, so store it immediately.
Destroying a token stops anything that uses it.

## POSIX

Turning POSIX on gives the account a GID number and login shell. On a service
account this **cannot be reversed**.

Removing POSIX from a person deletes the GID number, login shell and POSIX
password, and requires membership of `idm_admins`. Undo cannot restore them.

## Delete

**Delete** moves the account to the [recycle bin](Using-the-Interface#recycle-bin).
