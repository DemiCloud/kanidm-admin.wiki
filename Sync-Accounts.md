# Sync accounts

A sync account imports entries from another directory, such as FreeIPA or LDAP,
through a separate sync tool. The **Sync accounts** tab lists them.

Only `admin` can use this tab. For other accounts the server returns an empty
list. Changes need write mode.

## Create and open

**Edit > New > Sync account** asks for a name and an optional description.

Double-click a row, or choose **Open**, to change the name, the description and
the **Credential portal URL**, where users of imported entries change their
credentials. An emptied description or URL is removed. **Yielded attributes** lists what Kanidm
and users may change on imported entries; all other attributes belong to the
sync source. Separate names with spaces or commas and choose **Save**.

## Sync token

The sync tool signs in with a token. **Edit > Generate token** asks for a label
and shows the token once, so store it immediately. An account has one token:
generating another replaces it, and the sync tool stops working until it has the
new one. **Destroy token** removes it.

## Force refresh

**Edit > Force refresh** makes the sync tool send every entry again on its next
run.

## Finalise and terminate

Both remove the sync account and **cannot be undone**.

| Command | Imported entries |
|---|---|
| Finalise | Kanidm takes them over. Syncing the same source again will fail |
| Terminate | They are **deleted** |
