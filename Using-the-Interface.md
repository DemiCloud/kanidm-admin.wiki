# Using the interface

## Tabs

| Tab | Contents |
|---|---|
| Overview | State of the server and a summary of what it holds |
| Users | [People and service accounts](Users) |
| Groups | [Groups](Groups), with privileged groups marked |
| Clients | [OAuth2 clients](OAuth2-Clients) |
| Applications | [Applications](Applications) |
| Sync accounts | [Sync accounts](Sync-Accounts) |
| Recycle bin | Deleted entries |

## Overview

The Overview shows the server and its nodes, your signed-in identity, and the
certificate of the cluster URL: its names, issuer, expiry and whether it verifies
against the system roots or your CA file.

Select a count to open the matching tab. Accounts that have expired, or will
within 30 days, are listed separately.

## Working with tables

- **Actions:** right-click a row, or use the **Edit** menu.
- **Lists in a dialog**, such as members, keys or tokens: right-click a row to
  edit or remove it. Delete also removes the selected row, after a confirmation.
- **Create:** use **Edit > New**.
- **Edit a cell:** double-click it, or press F2 or Enter. Enter, Tab or clicking
  elsewhere saves; Esc cancels. Greyed cells are read-only.
- **Drop-downs:** type to filter. Where free text is allowed, such as the login
  shell, F4 or Alt+Down opens the list.
- **Refresh:** press F5.

## Search

**Edit > Find** filters the visible columns. Matching ignores case.

| Query | Matches |
|---|---|
| `admin` | Text containing `admin` |
| `res-*` | Text starting with `res-` |
| `*-admin` | Text ending with `-admin` |
| `res-* admin` | Both conditions |
| `-access` | Excludes text containing `access` |
| `"alice smith"` | The exact phrase |

## View options

| Option | Default | Effect |
|---|---|---|
| Columns | | Choose the columns shown |
| Show service accounts | On | Include service accounts under Users |
| Show built-in entries | Off | Include the entries Kanidm ships with |
| Group tree | Off | Show groups as a tree |

Your choices, the last tab and the window size are remembered.

## Undo

**Edit > Undo** (Ctrl+Z) reverses changes made since the application started,
newest first. An entry that has since been changed elsewhere is left alone.
Editing a cluster's name or URL, or removing it, forgets its undo history.

Some actions cannot be undone:

- passwords, client secrets, RADIUS secrets, API and sync tokens and reset links;
- anything done to a sync account;
- POSIX settings;
- changes to the password badlist;
- [domain settings](Domain-Settings);
- restoring an entry from the recycle bin.

Undo history is not saved when you quit.

## Password badlist and denied names

Both are in the **Edit** menu, on every tab. Members of `idm_admins` can see
them; other accounts, `admin` included, are told that they cannot.

**Password badlist** lists the passwords the server refuses. Type in **Search**
to narrow the list. **Add** takes one password per line; spaces and commas are
part of a password, and the server stores it in lower case. To take a password
out, right-click it and choose **Remove**, then confirm. Changes need write mode.

**Denied names** lists names that accounts and groups may not take. It is read
only: Kanidm 1.11 and 1.12 refuse every change to this list through their API.

## Recycle bin

Right-click a deleted entry and choose **Restore**.

## Help

- Rest the mouse pointer over an option for an explanation of it.
- **Help > Software bill of materials** lists what the program is built from.

## Terminal interface

Run with `--tui`, or set `DEMIGLASS_BACKEND=tui`. The terminal interface is also
used when no display is available. It offers the same tabs, dialogs and menus as
the window; Ctrl+Tab moves between the tabs of a dialog.
