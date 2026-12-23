# Using the interface

## Tabs

| Tab | Contents |
|---|---|
| Overview | State of the server and a summary of what it holds |
| Users | [People and service accounts](Users) |
| Groups | [Groups](Groups), with privileged groups marked |
| Clients | [OAuth2 clients](OAuth2-Clients) |
| Recycle bin | Deleted entries |

## Overview

The Overview shows the server and its nodes, your signed-in identity, and the
certificate of the cluster URL: its names, issuer, expiry and whether it verifies
against the system roots or your CA file.

Select a count to open the matching tab. Accounts that have expired, or will
within 30 days, are listed separately.

## Working with tables

- **Actions:** right-click a row, or use the **Edit** menu.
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

Some actions cannot be undone:

- passwords, client secrets, API tokens and reset links;
- POSIX settings;
- restoring an entry from the recycle bin.

Undo history is not saved when you quit.

## Recycle bin

Right-click a deleted entry and choose **Restore**.

## Terminal interface

Run with `--tui`, or set `DEMIGLASS_BACKEND=tui`. The terminal interface is also
used when no display is available. It offers the same tabs, dialogs and menus as
the window; Ctrl+Tab moves between the tabs of a dialog.
