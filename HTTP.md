# Proposed HTTP contract

[Roadmap](ROADMAP.md) · [Events](WEBSOCKETS.md) · [Privacy](PRIVACY.md) · [Tests](TESTING.md)

Current routes are relative to `/api/v2`. Proposed UUID routes omit the version prefix. The API team owns final request schemas
in [OpenAPI](https://github.com/ricardosaracino/snap-copy-api/blob/main/openapi.yaml). The operations under **Proposed** are design targets.
Clients must negotiate support before exposing them.

## Existing v2 behaviour

| Route                        | Current meaning                                                                                     |
| ---------------------------- | --------------------------------------------------------------------------------------------------- |
| `GET /environment`           | Public upload limits and retention settings                                                         |
| `PUT /transfer/:uuid`        | Client selects a fresh UUID. An empty request returns a sender grant once. A collision returns 409. |
| `POST /upload/:uuid`         | Authorized multipart upload. A repeated stored name replaces its previous contents.                 |
| `GET /download/:uuid`        | Return the available files. A live transfer may have zero files.                                    |
| `GET /download/:uuid/:slug`  | Current v2 file read by encoded Standard name or encrypted Secure name.                             |
| `HEAD /transfer/:uuid`       | Check the deadline without renewing it. A 404 alone cannot establish why a resource is missing.     |
| `DELETE /upload/:uuid/:slug` | Authorized removal of an original and its previews                                                  |

Secure operations use the `/secure` prefix. A file has its own fixed deadline. Authenticated
sender activity may extend transfer access without extending earlier files. The
[SQLite migration](handoffs/sqlite-wal.md) changes the file identifier in the proposed contract below.
Keep the upload grant in the creating client for ordinary shares. Never expose database paths,
engine versions or schema settings through the API.

The client supplies a complete JSON object to `PUT /secure/manifest/:uuid`. Keep `201` on first
publication, `204` on an identical retry and `409` on a conflicting valid retry. A file can arrive
first. `GET /secure/manifest/:uuid` returns `404` until publication and `200` with the object
while available. See the [manifest contract](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/secure-manifest.md#preserve-the-http-contract).

## File UUIDs

**Proposed replacement for the v2 file contract.** Use `uuid` in each file object and
`:fileUuid` in the route. Keep `:transferUuid` as the existing transfer UUID. Remove `slug`
from the new API. Uploads still use the existing multipart names. Transfer creation, manifest
publication, authentication, sharing links and live notifications keep their current meaning.

| Operation       | Standard route                                 |
| --------------- | ---------------------------------------------- |
| Upload          | `POST /upload/:transferUuid`                   |
| List            | `GET /download/:transferUuid`                  |
| Download        | `GET /download/:transferUuid/:fileUuid`        |
| Preview         | `GET /thumbnail/:transferUuid/:fileUuid`       |
| Large preview   | `GET /thumbnail/large/:transferUuid/:fileUuid` |
| Delete one file | `DELETE /upload/:transferUuid/:fileUuid`       |

Use the same routes under `/secure` except for large previews, which remain unsupported.
The upload response and the corresponding item in `files` have the same shape. For example,
a Standard document without previews returns the following object.

```json
{
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "filename": "report.pdf",
  "size": 1048576,
  "expiresAt": "2026-12-29T15:00:00.000Z",
  "thumbnailUrl": null,
  "thumbnailLargeUrl": null
}
```

Generate preview URLs with both UUIDs. Resolve the file under the requested mode and transfer.
Reject malformed UUIDs with `400`. Return `404` for missing, expired, superseded or unrelated
files. Preserve existing write-token checks. A replacement gets a new UUID. Never resolve
a failed UUID lookup by filename.

### Client transition

Changing the identifier affects current clients. Use an explicit API version boundary during
rollout. Keep the old v2 file routes isolated while supported clients still depend on them.
A temporary adapter can derive v2 identifiers from the exact stored Standard or encrypted
Secure name. Existing v2 name-based URLs keep their replacement semantics. The UUID routes
never redirect a stale UUID to a newer upload. No legacy identifier column is required. Never guess a contract from a path
segment's shape. Retire the adapter only after migration and compatibility checks.

- **Web** — use `uuid` for row identity, previews, downloads and deletes. Compare the returned
  Secure `filename` with the encrypted multipart name. Supply that name to the existing
  decryption code for filenames, originals and previews.
- **Android** — use `uuid` in file requests. Preserve `filename` separately when decrypting
  Secure names, originals and thumbnails. Retain duplicate-identifier validation.
- **Windows** — match upload responses with listing entries by `uuid`. Validate the encrypted
  filename against the submitted name independently of the file identifier.

Keep the encrypted file format and the transfer manifest unchanged. Update OpenAPI and
client fixtures at implementation time. Test both contracts against the same storage before
switching clients. See the [staging exercise](TESTING.md#sqlite-wal-recovery).

## Proposed compatibility and state

Add an optional capability set to the environment response after testing older strict decoders.
If any reject the additional fields, publish `GET /capabilities` separately. Absent flags disable new
actions. Use independent flags for `eventsV1`, `receiveV1`, `pairV1`, `requestsV1`, `receiptsV1`
and `burnV1`. Enforce policy on the server even when older clients know nothing about it.

For new clients define an authorized `GET /snapshots/:kind/:id` with `mode` explicit for transfers.
Return a revision, lifecycle state, server time, deadline and only the fields allowed to that viewer.
For a transfer, use [UUID file entries](#file-uuids) and an opaque `fileRevision` per publication.
A replacement always receives a new revision. Use a revision precondition on original reads and
receipt writes. Reject a stale read with 412 and a stale state change with 409. Leave old routes
compatible for ordinary transfers. Each scope has a monotonically increasing revision, including
deletes. Persist revisions or change the scope epoch on restart and force a fresh snapshot.

Credentials for private scopes use an authorization header, never a URL parameter. Exchange the QR
secret from the fragment in a redacted HTTPS body on a deliberate action. Remove it from browser
history immediately after parsing. Return no-store responses. Redact capability paths and bodies.
A link preview or opening an invitation page must never consume it.

## Proposed Reverse Copy

| Action                                                             | Result and boundary                                                                                                                                                       |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PC calls `POST /receive` with a sharing mode                       | Return a high-entropy invitation ID, single-use claim secret, receiver grant and server deadline. Keep the grant on the PC.                                               |
| PC subscribes to the receive scope                                 | Its owner-only snapshot shows waiting, claimed, accepted, sending, done, rejected, closed or expired. Subscribe before any transfer exists.                               |
| Phone opens `/send/:id#secret` or `/secure/send/:id#secret`        | These are web routes. The path ID names the invitation. It never grants transfer access by itself. Validate scheme, host, path, mode and secret.                          |
| Phone calls `POST /receive/:id/claim` with the secret after review | Compare and consume once under a lock. Return a scoped pending sender grant and a comparison code. Bound attempts and reject a second claimant.                           |
| PC calls `POST /receive/:id/accept` or `DELETE /receive/:id`       | After code comparison, allow the matching phone to start or revoke the invitation. A pending phone has no write access.                                                   |
| Phone calls `POST /receive/:id/start` with its pending grant       | Create a fresh transfer using the existing manager. Give only the phone the transfer write token. The receiver learns the read reference through its authorized snapshot. |
| Phone uses existing manifest and upload operations                 | Validate that the invitation is still accepting writes at admission and immediately before publication. Send a change event only after successful publication.            |
| Phone calls `POST /receive/:id/finish` or PC closes intake         | Freeze writes and revoke the pending grant. Preserve ordinary read access to accepted files until expiry. Emit a terminal intake event.                                   |

Bind invitations to mode, receiver and session lifetime. A collision must never return an existing
writer. Store only credential digests. Bound idle and abandoned reservations separately from active
transfer slots. For an ambiguous create or start response, use a scoped idempotency key and a
recoverable status. If a one-time grant was lost, cancel and start fresh without reissuing it to
another claimant. A Secure PC waits for the manifest and asks for the key locally.

## Proposed pairing

`POST /pairs` creates a temporary two-member room. Exchange a one-use secret with
`POST /pairs/:id/join`, then require each member to approve the same pending connection with
`POST /pairs/:id/approve`. Bind grants to the member, scope and deadline. Reject third members.
Use `POST /pairs/:id/offers` to post a new batch reference. Verify the offering member controls the
referenced transfer. Return the read reference only to the approved peer via the private snapshot.
A member-specific offer ID prevents duplication on retry. Never include a write token or key in
offers. `DELETE /pairs/:id` revokes membership and closes subscriptions. Clear queued offers on expiry.

## Proposed private requests

`POST /requests` issues an owner grant and a separate, revocable contribution link using the web route `/request/:id#secret`. Apply server
bounds to types, count, bytes, submissions and duration. A contributor exchanges the link secret at
`POST /requests/:id/submissions` for a narrow, short-lived submission grant. Unlike a pair invitation,
the request link can admit several independent submissions. Require each contributor to review the
destination and limits before sending.

- `POST /requests/:id/submissions/:submissionId/files` is append-only. Bind generated object IDs to
  one submission. Reserve aggregate storage and file slots atomically. Check type, size, request
  state and grant again at publication. Release reservations after cancellation or failure.
- Only the owner can list, preview, download or remove items at `/requests/:id/files` and its
  object subroutes. Require the owner on every read, including partial reads and events. Keep these
  objects out of ordinary UUID routes, thumbnail routes and public transfer indexes.
- `POST /requests/:id/close` revokes contribution access while preserving owner reads of accepted files.
  Reject in-flight publication after close. The owner's delete action and each file's expiry remove
  access. Losing the private owner grant requires a new request. Explain this before creation.
- Do not trust extensions or MIME labels. Limit preview decoding, rate-limit by grant and address,
  and supply a way to report abusive requests. Return generic errors without disclosing other submissions.

## Receipts and burn

Both options default off. Bind a policy to the transfer before the first upload through an atomic
policy-aware create operation, proposed `POST /transfers` with mode and policy. This operation is
separate from the existing empty-body PUT. Persist the policy before allowing reads. Suppress
unsupported combinations, including requests and clipboard-only copying in the first release.

| Evidence                                                                | Sender status    | Can remove the server copy? |
| ----------------------------------------------------------------------- | ---------------- | --------------------------- |
| Listing, thumbnail, HEAD, link preview                                  | Available        | Never                       |
| Original stream opened                                                  | Download started | Never                       |
| Browser handed bytes to its download manager                            | No confirmation  | Never                       |
| Client successfully closed a saved output and acknowledged its revision | Save confirmed   | Only when burn is enabled   |
| Connection failed, decryption failed, write failed or claim elapsed     | No confirmation  | Never                       |

1. A capable reader calls `POST /deliveries/claims` for a specific mode, transfer UUID, file UUID and revision.
   Validate read permission. Issue a short lease and random confirmation token bound to that download.
   For burn, allow one live lease per revision and reject competing claims with a retry deadline.
2. Require the lease on **every** original read path for a burn item. Reject unsupported direct or
   range requests. Bind the one stream to its claim. Release aborted attempts safely. A slow active
   stream may renew its lease within the file deadline. A lease cannot extend file retention.
3. After the server completed streaming and the client verified and closed the local output, the client
   calls `POST /deliveries/:claimId/confirm` with the token, revision and idempotency key. Record the
   client report once. Acknowledge duplicate confirmations consistently even after removal.
4. For burn, atomically mark the revision unavailable and record the receipt before returning success.
   Block all new reads, preview paths and stale writes to that revision. Remove the original and both
   previews through cleanup, retry disk failures and reconcile usage. Never delete a replacement.
   Retain the minimal sender-only result until the transfer deadline, even when the listing is empty.
5. On cancellation release the claim or let it expire. After restart, recover consumed states before
   serving bytes. If policy state is ambiguous, deny the protected read and reconcile it. Do not
   silently revert to public download behaviour.

Receipts are client reports. They cannot establish identity or human viewing. Keep them in a private sender
scope using a separate read-only receipt grant issued at creation. Do not keep the writer alive for
status updates. Disclose the limited retry guarantees before enabling burn.
