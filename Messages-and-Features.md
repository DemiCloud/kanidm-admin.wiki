# Messages and features

## Message queue

**Edit → Message queue…** lists the mail that the server has queued, with when it
was sent. Right-click a message:

- **Mark as Sent** (not yet sent): the message will not be delivered.
- **Send Again** (sent): needs KanIDM 1.12.

The list is visible to `idm_admin` and other members of `idm_message_admins`.
Delivery itself is done by KanIDM's mail sender, which is set up on the server.

## Server features

**Edit → Server features…** lists the server's feature switches. Right-click one
to enable or disable it. It needs KanIDM 1.12, and only `admin` sees the list.
