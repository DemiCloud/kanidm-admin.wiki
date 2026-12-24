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
| Credentials | What is set and its removal; reset links for people, API tokens for service accounts |
| SSH keys | Public keys on the account |
| Certificates | Client certificates of a person |
| POSIX | Shown when POSIX is on: GID, login shell and, for people, the POSIX password |
| RADIUS | People: the RADIUS secret |
| Sessions | Login sessions, which can be revoked |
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

For a person, the **Credentials** tab lists the password, TOTP codes, backup
codes and passkeys that are set. Right-click one and choose **Remove**, or
select it and press Delete, to delete it after a confirmation. Removal needs write mode and cannot be undone. Removing
the password removes its second factors with it; passkeys stay. The server
refuses to remove a single item if what is left would break the account
policy, such as the only second factor where one is required.

If the account you signed in with may not see a password, the Password row says
**Not visible to this account**. The server does not tell that account whether
one is set, and the row offers nothing.

kanidm-admin never sets a person's credentials. **Generate Reset Link** creates a link, also shown as a QR code,
with which they set their own credentials. **Email Reset Link** has the server
send it.

Treat a reset link like a password: anyone who has it can set the account's
credentials until it expires.

## Client certificates

The **Certificates** tab of a person lists the certificates they can
authenticate with: subject, expiry date and SHA-256 fingerprint.

**Add Certificate** takes a PEM file holding one certificate. A file that also
holds a private key is refused, so the key is never sent. Right-click a
certificate to remove it. Both can be undone with **Edit > Undo**.

Managing certificates needs `idm_client_certificate_admins`, which
`idm_admins` belong to. Other accounts see an empty list.

## RADIUS secret

On the **RADIUS** tab, **Show secret** reveals a person's RADIUS secret, if one
is set, with a button to copy it. **Generate** creates one, **Regenerate**
replaces it and **Delete secret** removes it. Changes need write mode and cannot
be undone.

By default `idm_admin` can do this; `admin` sees no secret, even when one is set.

## Sessions

By default the server shows a person's sessions only to that person, so this
tab is empty for other accounts, even for administrators, unless the server's
access controls have been changed to allow it. A service account's sessions
are visible to its administrators. They come from signing in with its
password; use of an API token is not listed.

**Sessions** lists the login sessions, newest first, with when
each was issued, when it expires and its access, **Read** or
**Read/Write**. To end one, right-click it and choose **Revoke**, or select it
and press Delete. This asks for confirmation and needs write mode. The session kanidm-admin is using is marked **This session** in the
**Current** column; revoking it may sign the app out (not if entering write mode
has since given the app a new session).

## Service account credentials

The **Credentials** tab of a service account lists its password, if set, and its
API tokens, with the type of each.

**Add API Token** creates a token with a label, an optional expiry date and, if
needed, write access. **Generate Password** sets a new random password. Either
secret is shown once, so store it immediately.

To remove a password or destroy a token, right-click it and choose **Remove**,
or select it and press Delete. Anything that uses it stops working. Removing the
password leaves the tokens. A password row also offers **Generate New
Password**.

An account that may list the tokens but not see the password, such as `admin`
looking at a service account, shows a Password row saying **Not visible to this
account**, set or not, above the tokens. Sign in as an account that may see it,
such as `idm_admin`, to find out.

## POSIX

Turning POSIX on gives the account a GID number and login shell. On a service
account this **cannot be reversed**.

Removing POSIX from a person deletes the GID number, login shell and POSIX
password, and requires membership of `idm_admins`. Undo cannot restore them.

## Test message

**Send Test Message** on a person's menu queues a test email to that person, to
check that the server can send mail. They need a mail address. See
[Messages and features](Messages-and-Features).

## Delete

**Delete** moves the account to the [recycle bin](Using-the-Interface#recycle-bin).
