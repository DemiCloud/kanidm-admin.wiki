# Applications

An application is something that takes passwords of its own, such as a mail
server that signs people in over LDAP. Each member of its group sets a password
for it, so their main password never reaches it.

The **Applications** tab lists them with their group. They are managed by
members of `idm_admins`; other accounts, `admin` included, see none.

| To | Do |
|---|---|
| Add one | **Edit > New > Application**, then give a name, display name and group |
| Change one | Double-click it, or **Open** from its menu |
| Delete one | **Delete** from its menu |

These changes can be reversed with **Edit > Undo**.

An application is also a service account, so it is listed under **Users** too
while service accounts are shown.

## Application passwords

A person's application passwords are theirs to set and remove, with the
`kanidm` command line. An administrator cannot do it for them.
