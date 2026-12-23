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

Right-click a client:

| Action | Effect |
|---|---|
| Edit | Change the name, display name and landing page |
| Redirect URLs | Add and remove the addresses users may return to |
| Scope maps | Grant scopes to a group |
| Supplementary scope maps | Grant extra scopes to a group |
| Settings | Turn the options below on or off |
| Claim maps | Give a group's members extra claim values |
| Set image | Upload the image shown for the application |
| Remove image | Delete that image (only when one is set) |
| Show secret | Display the client secret (confidential clients) |
| Reset secret | Issue a new secret (confidential clients) |
| Delete | Delete the client |

Resetting a secret stops the application working until you give it the new one.

## Settings

| Setting | Clients | Default |
|---|---|---|
| Require PKCE | Confidential | On |
| Ask users for consent | Confidential | On |
| Allow localhost redirects | Public | Off |
| Short usernames | Both | Off |
| Sign tokens with RS256 | Both | Off |

## Images

Type a file path or web address, choose **Browse...**, or drop a file onto the
window. PNG, JPEG, GIF, WebP and SVG are accepted, up to 256 KiB and 1024x1024.
On Linux you can also drag an image from a web browser. If a drop is refused,
paste the image's address instead. Image changes cannot be undone.
