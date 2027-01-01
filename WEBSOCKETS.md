# Shared WebSocket implementation

[Roadmap](ROADMAP.md) · [HTTP authority](HTTP.md) · [Operations](OPERATIONS.md) · [Client handoffs](handoffs/websockets.md)

**Decision.** Use one native WebSocket per active client window or foreground app. Multiplex the
scopes needed by that screen. Use HTTPS for mutations, files, thumbnails, manifests, snapshots and
confirmation. WebSocket messages tell clients what to refresh. A message alone cannot authorize
a download, trigger deletion, paste content or change a sharing policy.

## Ownership

| Consumer          | Scope      | When to subscribe                          | Refresh target                                             |
| ----------------- | ---------- | ------------------------------------------ | ---------------------------------------------------------- |
| Reverse Copy      | `receive`  | Waiting QR, pending phone or active intake | Invitation state and approved read reference               |
| Live gallery      | `transfer` | Open authorized gallery                    | Listing with file revisions, expiry and manifest readiness |
| Snap Copy Live    | `pair`     | Joining or paired                          | Member state and unread offers                             |
| Snap Request      | `request`  | Owner view only                            | Owner's submissions and remaining capacity                 |
| Receipts and burn | `receipt`  | Sender with a private receipt grant        | Per-revision status without recipient identity             |

Paste, Share, Lens, metadata cleaning and one-off Chrome sends do not open their own sockets.

## Protocol v1

Public endpoint `wss://snapcopy.cc/api/v2/events` maps to `/events` on NestJS. Use a standards-based
`ws` transport with a Nest gateway and an explicit JSON adapter. Test the wire format against
browser WebSocket, Android OkHttp and Windows MessageWebSocket. Avoid a client-specific framing
protocol. Advertise support through `eventsV1`. Require TLS outside local development.

1. Validate the HTTPS caller's read access at `POST /event-tickets`. The body identifies kind, mode,
   ID and requested role. Use the ordinary read capability only for ordinary shared transfers.
   All other scopes require the matching grant. Issue a single-use opaque ticket, suggested TTL
   30 seconds. Bind it to one scope and role. Store a digest. Leave transfer deadlines untouched.
2. Validate the upgrade path and exact browser Origin against the deployment allowlist. Reject
   unexpected browser origins. Native clients without Origin still require a valid ticket. Limit
   unauthenticated sockets and close idle handshakes after five seconds. Never put a ticket, transfer
   ID, key or authorization header value in the socket URL or subprotocol.
3. Send a subscribe frame per scope. Consume the ticket atomically. Register the listener before
   replying with the current epoch and revision. Bind the connection-local subscription ID to that
   authorization. Reject duplicates and forbid a user-supplied room name as proof of access.
4. After the acknowledgement, fetch the authorized HTTP snapshot. Buffer only the highest pending
   revision during the read. Apply a snapshot only for the current scope, mode and epoch. Ignore
   out-of-order responses. Refetch once if a newer revision arrived during the read.
5. Authorize each scope until it is revoked or expires. Stop delivery and release listeners on
   unsubscribe, close, permission loss or expiry. A socket, ticket or heartbeat never renews access.

### Example exchange

One JSON object per text frame, in order. The ticket below is a placeholder. The client sends
the first and last frames. The server sends the others.

```json
{ "v": 1, "type": "subscribe", "sub": "gallery", "ticket": "EXAMPLE_ONLY" }
```

```json
{ "v": 1, "type": "subscribed", "sub": "gallery", "epoch": "demo", "rev": 7 }
```

```json
{ "v": 1, "type": "transfer.changed", "sub": "gallery", "epoch": "demo", "rev": 8 }
```

```json
{ "v": 1, "type": "unsubscribe", "sub": "gallery" }
```

| Server frame       | Producer                                                              | Receiver behaviour                                                                                        |
| ------------------ | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `receive.changed`  | Claim, approval, start or finish                                      | Fetch state. Change from waiting to gallery only after approval and a read reference.                     |
| `transfer.changed` | Commit original, replace, remove, expire, publish manifest or consume | Coalesce bursts and reconcile the snapshot. Retain local file expiry timers.                              |
| `pair.changed`     | Membership or offer commit                                            | Refresh private offers and deduplicate by offer ID.                                                       |
| `request.changed`  | Accepted submission, removal or close                                 | Refresh owner view. Contributors receive no collection events.                                            |
| `receipt.changed`  | Confirmation or status change                                         | Refresh the corresponding sender-only status.                                                             |
| `scope.ended`      | Terminal loss of the scope                                            | Stop retrying, clear secrets and remove protected views. A finished intake may leave a readable transfer. |
| `error`            | Bad frame, denied subscription, capacity or unsupported version       | Return a stable error code and optional retry delay. Never echo credentials or private data.              |

Publish **after** a successful state change. Increment the revision with that change, then fan out
outside the storage lock. Enqueue only invalidations. On dispatch failure close affected connections
so clients resynchronize. Expiry must also work without delivery of a final event. Compare epochs
on resubscription and discard stale messages from old connections. Never include names, file UUIDs,
bytes, user text, paths, direct links, passphrases, preview content or tokens in server events.

## Recovery without continuous polling

- On normal operation, each subscription starts with one snapshot. Idle galleries issue zero list
  or HEAD loops. Keep the existing single deadline check. Use protocol ping and pong for liveness.
- Collapse changes within a proposed 200 ms window. Permit one read in flight per scope and one
  pending refresh. Ignore duplicate revisions. A gap, new epoch or reconnect forces a full snapshot.
- On interruption, show **Reconnecting**. Try fresh tickets after jittered delays of 1, 2, 4, 8 and
  16 seconds. Honour a longer server retry delay. Stop on revocation, expiry or rejection. After
  five failures show **Refresh** and **Reconnect**. Never start an unbounded HTTP loop.
- With blocked upgrades, manual refresh fetches a single authorized snapshot, including while
  waiting for a phone. Reconnect once on foreground or network recovery. Preserve HTTP uploads
  and downloads already in progress. Never infer completion from silence.
- Start with a 25-second server ping and a 10-second pong deadline. Bound frame size (4 KiB),
  subscriptions (8 per connection), pending writes and messages per client. Reject binary frames.
  Close slow consumers and recover by snapshot. Tune limits using [capacity tests](OPERATIONS.md).

## Single process first

Keep a bounded subscription registry in the API process. Persist authoritative resources, revisions,
deadlines and consumed states independently of the socket. Invalidate unused tickets on restart.
For several API instances, provide shared grant state, atomic claims, a shared revision source and
cross-instance notification delivery before scaling out. Sticky routing alone cannot deliver a
publisher's update to a subscriber on a different instance.

[WebSocket security guidance](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html) · [Nginx proxying](https://nginx.org/en/docs/http/websocket.html) · [Cloudflare connection behaviour](https://developers.cloudflare.com/network/websockets/)
