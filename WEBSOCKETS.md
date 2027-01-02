# Shared WebSocket implementation

[Roadmap](ROADMAP.md) · [HTTP contract](HTTP.md) · [Operations](OPERATIONS.md) · [Client handoffs](handoffs/websockets.md)

The server signals when a client should fetch a fresh snapshot. HTTPS carries file bytes,
manifests, policy edits and confirmations. A frame alone cannot record a receipt, delete a
file or establish that someone saved it.

## Ownership

| Scope | HTTPS ticket authorization | Notification and snapshot |
| --- | --- | --- |
| `receive` | Invitation write bearer | `receive.changed` refreshes `GET /receive/:uuid?mode=standard` or `mode=secure` and the gallery when readable. |
| `transfer` | Public read by transfer UUID and mode | `transfer.changed` refreshes `GET /download/:uuid`. |
| `receipt` | Receipt bearer | `receipt.changed` refreshes `GET /transfer/:uuid/status`, including files, deletions, burn edits and receipts. |

The last two HTTP reads use the `/secure` prefix in Secure Copy. Ticket issuance and the
upgrade use the same path for both modes. Web and Android share one connection across
active subscriptions. Windows uses one active scope per watcher. Senders need just the
private subscription. Pairing and private requests remain proposals.

## Protocol v1

1. POST `/api/v2/event-tickets` with exactly `kind`, `mode` and `id`. Use the bearer above
   only on the HTTPS request. A 201 response contains `ticket` and `expiresAt`. The ticket
   is single-use and valid for up to 30 seconds, capped by scope expiry.
2. Open `wss://snapcopy.cc/api/v2/events` without a query string or subprotocol. Subscribe
   within five seconds. Use a unique subscription ID of 1–64 ASCII letters, digits,
   underscores or hyphens. Send text frames no larger than 4,096 bytes.
3. After `subscribed`, read the current snapshot. Reconcile by file UUID. Ignore duplicate
   or older changes and late messages for retired subscriptions. A fresh acknowledgement
   establishes its own epoch and revision. Never compare revisions across connections.
4. A `scope.ended` frame can share the latest revision. Stop that subscription and recheck
   the corresponding HTTP state. Older end frames cannot override newer changes.
   Send `unsubscribe` when leaving early. Close the connection after its last subscription.

### Example exchange

The first and last messages come from the client. The ticket below is a placeholder.

```json
[
  { "v": 1, "type": "subscribe", "sub": "gallery", "ticket": "<single-use ticket>" },
  { "v": 1, "type": "subscribed", "sub": "gallery", "epoch": "example", "rev": 0 },
  { "v": 1, "type": "transfer.changed", "sub": "gallery", "epoch": "example", "rev": 1 },
  { "v": 1, "type": "unsubscribe", "sub": "gallery" }
]
```

## Recovery without continuous polling

A `DENIED` frame may mean the ticket expired during connection. Retry with backoff and
a fresh HTTP authorization check. Stop retrying on HTTP 401, 403, 404 or 410. Never
replay a ticket. Other errors are `BAD_FRAME`, `DUPLICATE` and `CAPACITY`. Reconnect with
a new ticket per active scope and refresh once. Healthy subscriptions need no polling.
Web uses visible-tab polling during outages and suspends it when the socket returns.

## Single process first

Use one API process. Tickets, event channels and active invitations are in memory.
The gateway allows up to eight subscriptions per connection and 32 frames per second,
pings every 25 seconds and waits up to ten seconds for a pong. Keep the proxy timeout
above that window. A restart ends active intake and requires fresh tickets. Published
files retain their deadlines. Every API deployment clears transfer storage.

Check the [gateway](https://github.com/ricardosaracino/snap-copy-api/blob/main/src/events/events.gateway.ts),
[HTTP and socket tests](https://github.com/ricardosaracino/snap-copy-api/blob/main/src/events/events.e2e-spec.ts)
and [proxy checks](https://github.com/ricardosaracino/snap-copy-ops#delivery-checks) together.
