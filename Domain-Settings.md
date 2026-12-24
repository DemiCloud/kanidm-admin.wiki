# Domain settings

**Settings > Domain settings** changes settings for the whole Kanidm domain.
Only `admin` can see them. Changes need write mode and cannot be undone with
**Edit > Undo**.

## Details

| Setting | Meaning |
|---|---|
| Display name | The name Kanidm shows for the domain. Empty for the server's default |
| LDAP base DN | Empty to derive it from the domain name |
| LDAP query limit | The most attributes one LDAP search may ask for. Empty for the server's default |
| Account recovery | Users may ask for a link to reset their own credentials |
| LDAP password sign-in | LDAP clients may sign users in with their POSIX password |
| Easter eggs | The server's easter eggs |

Choose **Save** to apply. Account recovery needs Kanidm 1.10 or later. Kanidm
1.8 does not let you change easter eggs.

## Token keys

The keys that sign and encrypt the domain's tokens. **Revoke** stops everything
made with a key at once, which can sign users out. It cannot be undone.

## Image

Upload an image from a file or URL, or remove the one that is set.
