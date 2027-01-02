# HTTP contract and proposals

[Roadmap](ROADMAP.md) · [Events](WEBSOCKETS.md) · [Privacy](PRIVACY.md) · [Tests](TESTING.md)

Current routes are relative to `/api/v2`. The API team owns final request schemas
in [OpenAPI](https://github.com/ricardosaracino/snap-copy-api/blob/main/openapi.yaml). The operations under **Proposed** are design targets.
Implement one contract across the suite. Keep proposed routes out of active clients.

## Existing v2 behaviour

| Route                            | Current meaning                                                                                     |
| -------------------------------- | --------------------------------------------------------------------------------------------------- |
| `GET /environment`               | Public upload limits and retention settings                                                         |
| `PUT /transfer/:uuid`            | Client selects a fresh UUID v4. An empty request returns a sender grant once. A collision returns 409. |
| `POST /upload/:uuid`             | Authorized multipart upload. A repeated stored name replaces its previous contents.                 |
| `GET /download/:uuid`            | Return the available files. A live transfer may have zero files.                                    |
| `GET /download/:uuid/:fileUuid`  | Read the original with a required download claim.                                                |
| `HEAD /transfer/:uuid`           | Check the deadline without renewing it. A 404 alone cannot establish why a resource is missing.     |
| `DELETE /upload/:uuid/:fileUuid` | Authorized removal of an original and its previews                                                  |

Secure operations use the `/secure` prefix. A file has its own fixed deadline. Authenticated
sender activity may extend transfer access without extending earlier files.
Every API deployment ends all shares under the [storage policy](handoffs/sqlite-wal.md).
Keep the upload grant in the creating client for ordinary shares. Never expose database paths,
engine versions or schema settings through the API.

The client supplies a complete JSON object to `PUT /secure/manifest/:uuid`. Keep `201` on first
publication, `204` on an identical retry and `409` on a conflicting valid retry. A file can arrive
first. `GET /secure/manifest/:uuid` returns `404` until publication and `200` with the object
while available. See the [manifest contract](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/secure-manifest.md#http-contract).

### Current Reverse Copy

`POST /receive` accepts `{mode}` and returns the UUID, write token, server time and
intake deadline. Use the write bearer on `GET /receive/:uuid?mode=standard` or
`mode=secure` to read readiness and obtain the separate receipt token. DELETE on
the same URL closes intake and private status. Published files retain their own
deadlines and outstanding downloads can still confirm. The approval steps below
are a proposal. See [event scopes](WEBSOCKETS.md#ownership).

## File UUIDs

Use the server-issued lowercase UUID v4 in each file object's `uuid` and as `:fileUuid` in
the route. The transfer UUID remains the parent identifier. Keep `filename` separate.
Transfer creation, manifest publication, authentication and sharing link formats are unchanged.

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
  "burn": false,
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

Release Web, Android, Windows and the API together on `/api/v2`. Support one file
contract. Reject entries with missing, malformed or duplicate file UUIDs. Never derive a
request path from a filename or retry against another identifier.

- **Web** — use `uuid` for row identity, previews, downloads and deletes. Compare the returned
  Secure `filename` with the encrypted multipart name. Supply that name to the existing
  decryption code for filenames, originals and previews.
- **Android** — use `uuid` in file requests. Preserve `filename` separately when decrypting
  Secure names, originals and thumbnails. Retain duplicate-identifier validation.
- **Windows** — match upload responses with listing entries by `uuid`. Validate the encrypted
  filename against the submitted name independently of the file identifier.

Keep the encrypted file format and transfer manifest unchanged. Check each client's
fixtures against OpenAPI and the [staging exercise](TESTING.md#sqlite-wal-recovery).

## Proposed snapshot state

Keep the public environment response unchanged. Do not negotiate older contracts.

For new clients define an authorized `GET /snapshots/:kind/:id` with `mode` explicit for transfers.
Return a revision, lifecycle state, server time, deadline and only the fields allowed to that viewer.
For a transfer, use [UUID file entries](#file-uuids) and an opaque `fileRevision` per publication.
A replacement always receives a new revision. Use a revision precondition on original reads and
receipt writes. Reject a stale read with 412 and a stale state change with 409. Keep the UUID routes
for ordinary transfers. Each scope has a monotonically increasing revision, including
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

Use the following routes under both the Standard and Secure prefixes.
Listings have a single `files` array. Each entry includes `burn`. Private status carries
receipts. Keep claims, grants and all private responses out of logs and caches.

| Request | Authorization and outcome |
| --- | --- |
| `PUT /transfer/:uuid` | Empty body. A 201 returns `expiresAt`, `writeToken`, `receiptToken` and `recoveryToken`. |
| `POST /upload/:uuid` | Write bearer. Send `X-Snap-Copy-Burn: 1` to enable burn on publication. |
| `PUT /transfer/:uuid/burn` | Write bearer and `{fileUuids, enabled}`. A 204 applies the batch. A conflict rejects it together. |
| `GET /transfer/:uuid/status` | Receipt bearer. Returns files, receipts, deadline and the Secure manifest when present. |
| `GET /download/:uuid/:fileUuid` | No range or incoming claim. Read the fresh `X-Snap-Copy-Claim` header and optional `X-Snap-Copy-Burn: 1`. |
| `POST /transfer/:uuid/claim/:fileUuid/confirm` | Present the claim header after successful delivery. Retry uncertainty with the same claim. The result contains `burned`. |
| `DELETE /transfer/:uuid/claim/:fileUuid` | Release the claim after an unsuccessful save. Disconnecting a partial stream releases it on the server. |

All original downloads require a claim. A sender uses the receipt bearer for private
status and a short-lived ticket for the `receipt` scope. Its changes include additions,
deletions and burn edits. A sender needs no second listing subscription. Reconcile over
HTTPS after each subscription or reconnection.

Web confirms after receiving and, if necessary, decrypting the file and requesting a
browser download. Android and Windows confirm after saving. A receipt identifies the
file, confirmation time and burn result. It cannot establish identity or prove that a
recipient kept or opened the file. Previews never count.

Validate a sender snapshot before applying any of it. Require one receipt at most per
file UUID. A burned UUID cannot appear in the active file list. A retained file with a
receipt must have burn off. Receipts may outlive the corresponding file. If the snapshot
contradicts these rules, keep the last confirmed state and report the failed refresh.
Check that the upload response echoes the requested burn setting before marking it complete.

Burn starts off. The write grant authorizes changes by file UUID. A protected file has
one exclusive claim. Confirming it removes server access to the original and previews
and records a receipt. Repeating confirmation with the same claim is safe. A cancelled
or failed operation before confirmation must release its claim.

Warn recipients before downloading. Web confirms at browser handoff, so cancelling the
browser save afterwards can still consume a file. Android and Windows confirm after
saving. Burn never removes an existing local copy.

### Sender recovery

`POST /transfer/:uuid/recover` accepts `{recoveryToken}` and returns three fresh grants.
Concurrent redemption has one winner. Stale or invalid tokens return 401.

A sender-created transfer returns three different grants. Web keeps the recovery token in
the private sender URL fragment. Redeeming it rotates the write, receipt and recovery
tokens together. The old address stops working. This does not extend the deadline.
A Secure Copy sender must enter the original key again. Local queues cannot be recovered.

Windows checks and discards the recovery token. Reverse Copy uses a temporary invitation
and has no recovery grant. Never put sender credentials in a download URL or QR code.
