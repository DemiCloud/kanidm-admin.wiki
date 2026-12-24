# Raw entries and export

These are in the **Edit** menu, next to the domain settings.

## Raw entries

**Raw entries** sends your JSON to the server's generic entry operations and
shows the answer. Use it for what no other page offers.

| Operation | Request |
|---|---|
| Search | `{"filter": {"eq": ["name", "idm_admins"]}}` |
| Create | `{"entries": [{"attrs": {"class": ["group"], "name": ["example"]}}]}` |
| Modify | `{"filter": {…}, "modlist": {"mods": [{"present": ["description", "text"]}]}}` |
| Delete | `{"filter": {…}}` |

A change asks first. Modify and delete say how many entries the filter matches.
There is no undo. The server still applies your access rights.

## Export membership graph

Saves who is a member of which group, as Mermaid (`.mmd`) or Graphviz (`.dot`).
Dynamic groups are left out, because they hold everyone of a kind.

## Save API description

Saves the server's OpenAPI document, which lists its REST routes.

KanIDM 1.11 and later does not let anyone read the schema, so there is no schema
browser.
