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
| Show secret | Display the client secret (confidential clients) |
| Reset secret | Issue a new secret (confidential clients) |
| Delete | Delete the client |

Resetting a secret stops the application working until you give it the new one.
