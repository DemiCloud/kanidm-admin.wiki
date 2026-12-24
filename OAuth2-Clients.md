# OAuth2 clients

The **Clients** tab manages applications that sign users in through Kanidm.

## Create a client

Choose **Edit > New** and select a type:

| Type | Use for |
|---|---|
| Confidential client | Server applications that can keep a secret |
| Public client | Browser, mobile and desktop applications that cannot |

Each client needs a name, a display name and a landing page. New clients require
redirect URLs to match exactly.

## Configure a client

Double-click a client, or right-click it and choose **Open**:

| Tab | Contents |
|---|---|
| Details | Name, display name, landing page and the [settings](#settings); **Save** writes what changed. Confidential clients also have **Show secret** and **Reset secret** |
| Redirect URLs | The addresses users may return to |
| Scope maps | Scopes granted to a group. Choose the group from the list, filtered as you type. For scopes, pick the usual ones or type your own, shown as removable chips. Select a map and press Edit, or double click it, to change its scopes |
| Extra scopes | Supplementary scope maps |
| Claim maps | Extra claim values for a group's members; the group is chosen from the same filtered list. Select a map and press Edit, or double click it, to change its values, shown as removable chips, and how they are joined (the join applies to the whole claim) |
| Keys | The keys that sign and encrypt the client's tokens. **Rotate Keys** makes new ones and keeps old tokens valid; **Revoke** stops a key's tokens at once. Neither can be undone |
| Image | The image shown for the application |
| All attributes | Everything the server returns |

Resetting a secret stops the application working until you give it the new one.
To delete a client, right-click it and choose **Delete**.

## Settings

| Setting | Clients | Default |
|---|---|---|
| Require PKCE | Confidential | On |
| Ask users for consent | Confidential | On |
| Allow localhost redirects | Public | Off |
| Device sign-in | Both | Off |
| Short usernames | Both | Off |
| Sign tokens with RS256 | Both | Off |

**Refresh token lifetime** is in seconds; empty uses the server's default. It needs
Kanidm 1.10 or later: older servers refuse a value.

## Images

The **Image** tab shows the current image. Type a file path or `https://` address
(redirects to plain HTTP are refused),
choose **Browse...**, or drop a file onto the window while the tab is open, then
choose **Upload**. **Remove** deletes the image. PNG, JPEG, GIF, WebP and SVG
are accepted, up to 256 KiB and 1024x1024. On Linux you can also drag an image
from a web browser. If a drop is refused, paste the image's address instead.
Image changes cannot be undone.

SVG images have no preview, and the terminal interface draws no images.
