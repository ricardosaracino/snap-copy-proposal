# Operations review for storage and shared events

[Event protocol](WEBSOCKETS.md) · [Current proxy](https://github.com/ricardosaracino/snap-copy-ops/blob/main/snapcopy.conf) · [Current deployment guide](https://github.com/ricardosaracino/snap-copy-ops)

This is a proposed deployment checklist. No production configuration is changed by this proposal.

## SQLite WAL readiness

Follow the [Ops handoff](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md)
and [API handoff](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sqlite-wal.md)
for the [storage milestone](ROADMAP.md#sqlite-wal). Keep the database outside both upload
roots. Stop writes during import. Verify sender access, individual expiry, Secure Copy unlock,
Reverse Copy restart behaviour and used and reserved capacity on a staging host. Rehearse
recovery with matching file and database snapshots. Follow the
[UUID migration checks](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md#file-uuid-checks)
to verify original and preview paths, proxy routing and compatibility with current clients.
SQLite itself needs no new network service.
The remaining upgrade steps apply to WebSockets.

## Before enabling clients

1. Add server capability flags with new session creation disabled. Preserve all v2 reads and uploads.
   Start with a single API process. Verify expiry cleanup and restart recovery against temporary data.
2. Review an exact Nginx location for `/api/v2/events` that forwards to upstream `/events`. Preserve
   the existing prefix rewrite for HTTP, including multipart limits, cancellation and response headers.
   Forward HTTP/1.1 Upgrade and Connection explicitly, pass Origin unchanged, set the trusted proxy
   headers and disable cache and buffering. Allow only the intended upgrade route and methods.
3. Confirm WebSocket support through Cloudflare. Exclude event and grant paths from cache. Align
   idle timeouts with the heartbeat budget. Test the production-equivalent origin through the edge.
   Audit Content Security Policy in the server and build checks. Permit the exact WSS source if
   required, keeping all other sources restricted.
4. Verify the Angular fallback serves receive and send links on direct navigation. A URL fragment
   must never be sent to access logs. Disable request body, sensitive path, frame and authorization
   logging across edge, proxy, API, crash reporting and troubleshooting tools.
5. Test configuration in staging, including `nginx -t`, the Ops configuration tests, browser CSP
   checks and a real 101 handshake. Confirm invalid origins and missing tickets cannot subscribe.
   Exercise Standard and Secure upload, cancel, download and cleanup through the same proxy.

## Capacity tests

Run an idle baseline, then 25, 100 and 250 synthetic subscribers in staging. Hold each level for
ten minutes. Add a burst of 100 publishes to one gallery, slow readers, expiry and a simultaneous
reconnect. Compare memory, open descriptors, event-loop lag, queue depth, snapshot request count,
API errors and upload latency with the baseline. Use generated files and discard test data.

- Require zero periodic listing requests from healthy idle galleries and bounded reads under bursts.
- Confirm counts return to baseline after closing clients. Cap concurrent connections and tickets
  before reaching descriptor or memory limits. Leave headroom for uploads and preview generation.
- Track aggregate upgrade success, rejected grants, reconnects, dropped queues, event delay and
  snapshot failures. No transfer IDs, client addresses, filenames or secrets in metric labels.
- Enable internal clients first, then one feature at a time. Stop expansion for missed changes,
  unexpected grants, repeated upgrade failures, unbounded growth or regressions in ordinary uploads.

## Rollback

Before reverting the API, check schema compatibility and whether the service has accepted
writes since migration. Recover the matching file and metadata state together. Follow the
[storage rollback criteria](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md#5-rollback-criteria).

Disable new invitations, pairs, requests and policy creation. Let active HTTP work drain. Keep
authorization, revocation and burn enforcement online for existing resources. Disable event discovery
and close sockets with a reconnect hint only if recovery is expected. Clients show manual refresh.
Revert the gateway and proxy changes after connections drain. Never downgrade to a reader that
ignores a protected file. Retain a compatible reader or deny affected reads until cleanup completes.

Verify old QR codes, private collection isolation, consumed files, retention jobs and both sharing
modes after rollback. Record the staged result in the Ops change review before a production rollout.
