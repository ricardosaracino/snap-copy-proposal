# Snap Copy project suite handoff

[Proposal](../README.md) · [Roadmap](../ROADMAP.md) · [Feature handoffs](README.md) · [Acceptance tests](../TESTING.md) · [Deployment](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md)

Start here when taking over the suite. This review covers the seven repositories on 30 December 2026. The source references identify the builds reviewed. Verify the actual release candidates
and the running service separately.

## Working agreements

- Use one UUID-only file contract across the API, Web, Android and Windows. Release the matching
  clients together. The [file contract](../HTTP.md#file-uuids) takes precedence over any older
  handoff that suggests a second file identifier, adapter or transition period.
- Transfers are disposable. **Every API deployment clears all transfers and creates the
  target build's schema from scratch.** This includes redeploying the same build and rolling
  back. There is no data migration. A normal restart reopens SQLite and preserves unexpired
  files. See the [storage decision](sqlite-wal.md) and [operator procedure](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md).
- Start in the owning repository's `AGENTS.md`. Check for local changes before editing. Keep
  feature work in its own handoff and production configuration in Ops. No release is implied
  by a change to these documents.

## Repository map

| Repository                                                                                                    | Responsibility                                                                         | First check                                                                                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Proposal](../README.md)                                                                                      | Decisions, shared contracts, feature dependencies and acceptance criteria              | Compare [current HTTP](../HTTP.md#existing-v2-behaviour) with the proposed extensions.                                                                                                                                                                                                     |
| [API](https://github.com/ricardosaracino/snap-copy-api/tree/44005f146baf0e9bc906fb93f01e8588e24706e8)         | NestJS, transfer access, SQLite WAL, local files, previews, cleanup and Receive events | Check [OpenAPI](https://github.com/ricardosaracino/snap-copy-api/blob/main/openapi.yaml), [file UUIDs](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/file-uuids.md) and [schema](https://github.com/ricardosaracino/snap-copy-api/blob/main/src/database/schema.ts). |
| [Web](https://github.com/ricardosaracino/snap-copy-web/tree/86e9b49569886f07a6109a7e074e5b2d9dff254e)         | Angular upload queue, QR links, browser send and receive, encryption and downloads     | Check [response validation](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/file-uuids.md), gallery identity and replacement.                                                                                                                                          |
| [Android](https://github.com/ricardosaracino/snap-copy-android/tree/28549a3c82254e3ceb64842873e6bab52f2cddf4) | Kotlin scanner, incoming links, previews, local saves and Reverse Copy uploads         | Check [file requests](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/file-uuids.md), decryption and retry after a failed save.                                                                                                                                    |
| [Windows](https://github.com/ricardosaracino/snap-copy-windows/tree/5d0ff7a70e06f4414004cf059b76fc6a46cfc5f1) | Explorer send, share window and receiving into a chosen folder                         | Check [upload and receive identity](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/file-uuids.md), retries and collision handling.                                                                                                                                |
| [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/tree/a9177343f6d0626185815c0efe017b4ea39bb775)   | Planned extension for user-selected content                                            | Follow the [extension checklist](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/TESTING.md). No extension build is required for the current release.                                                                                                                        |
| [Ops](https://github.com/ricardosaracino/snap-copy-ops)                                                       | Nginx, systemd, private environment, storage reset and verification                    | Rehearse the [deployment guide](https://github.com/ricardosaracino/snap-copy-ops/blob/main/README.md#deploy-the-api) on disposable storage.                                                                                                                                                |

## Follow a transfer

1. **Standard.** A client creates a transfer with a fresh transfer UUID and keeps the returned
   write token private. It uploads over HTTPS. The API publishes the original and previews
   under a server-issued file UUID and records sizes and deadlines in SQLite. The QR code
   shares the transfer read link. Readers list files and use the two UUIDs to fetch each item.
2. **Secure.** Use the Secure routes. Encrypt locally and share the key separately. The client
   publishes a [manifest](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/secure-manifest.md)
   and encrypted files in either order. The API stores one validated JSON value. Keep the
   encrypted filename for local decryption. A missing manifest or wrong key must leave the
   content locked.
3. **Reverse Copy.** The receiving device opens a session with `POST /receive`. The private
   send QR carries a write token in its fragment. Anyone with it can write during the intake
   window. A phone browser can send without installing an app. Use the ordinary upload queue.
   Closing intake stops writes. Published files remain readable until deletion, expiry or an
   API deployment.
4. **Live updates.** Exchange a short-lived ticket via `POST /event-tickets` and connect to
   `/events` under the API prefix. Treat `receive.changed` as a prompt to check
   `GET /receive/:uuid?mode=standard` or its Secure equivalent, then refresh the list over
   HTTPS when readable. Reconnect with a new ticket and repeat the check. Merge by file UUID. Provide manual
   refresh on failure and avoid continuous polling. The broader [event protocol](../WEBSOCKETS.md)
   and per-device invitation approval are proposals.

## Release sequence

| Step                   | Owner and evidence                                                                                                                                                                                                                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Check the contract  | API, Web, Android and Windows run the same [file cases](../TESTING.md#sqlite-wal-recovery). At the reviewed commits the API returns `uuid` and the three client parsers still expect the previous field. Verify the updated builds together before deployment.                                                                                          |
| 2. Test builds         | API and Web each run `npm ci` and `npm run check`. Android runs `./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug :app:lintRelease` and device tests. On Windows run the [test projects](https://github.com/ricardosaracino/snap-copy-windows/blob/main/README.md), including `dotnet run --project tests/Transfer.Tests`.            |
| 3. Rehearse Ops        | Run `node --test scripts/config.spec.mjs`. Stage two consecutive deployments with disposable data. The second must invalidate every old link. Restart the same service separately and confirm valid files survive.                                                                                                                                      |
| 4. Verify the network  | Check the public API prefix, upload limits and cache bypass. Verify a real WebSocket upgrade returns 101 through the proxy. The reviewed [Nginx template](https://github.com/ricardosaracino/snap-copy-ops/blob/61a02d205b48902611ded48497324e4262922323/snapcopy.conf) lacks explicit upgrade forwarding. Resolve this before relying on live updates. |
| 5. Cut over            | Announce the loss of active shares. Keep traffic closed while Ops stops the API, installs the build, clears both upload roots and SQLite, initializes the schema, starts one process and checks the matching clients.                                                                                                                                   |
| 6. Accept or roll back | Test the matrix below, then reopen traffic. If a check fails, keep maintenance active. Fix the build or redeploy the previous verified build with its matching clients and a fresh empty store. Cleared files cannot be recovered.                                                                                                                      |

## Cross-client acceptance

- Send two files from Web and Windows. Read them on Web and Android. Repeat in both modes.
  Check both preview sizes where supported. Replace one file by stored name and confirm its
  previous UUID cannot read or delete the new file. Exercise cancellation and retry.
- Receive on Web and Windows from a phone browser or Android. Disconnect the receiver during an
  upload. Reconnect and verify that every available item appears once. Close intake and reject a
  new upload. Check that a saved local file remains unchanged.
- Test an invalid write token, the wrong Secure key, a late manifest, individual expiry and
  cleanup. Reject access to a file through another transfer or mode. Verify deployment clears
  even unexpired data and leaves local downloads intact.
- Record build commits, client combinations, database and engine versions, pass or fail, and any
  blocker. Keep identifiers, tokens, filenames, keys and manifest contents out of evidence.

## Feature work after the baseline

Use the [feature index](README.md) for repository-specific tasks. Each proposal has its own release gate.

| Work                                                                                                                                                             | Dependency                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| [Reverse Copy](reverse-copy.md), [live gallery](live-gallery.md) and [WebSockets](websockets.md)                                                                 | Extend the existing Receive flow with scoped permissions and recovery checks.                     |
| [Snap Paste](snap-paste.md), [Strip metadata](strip-metadata.md), [Android Share](android-share.md), [Snap Lens](snap-lens.md) and [Chrome](snap-copy-chrome.md) | Reuse reviewed inputs and the upload queue. Verify permissions, cancellation and outgoing bytes.  |
| [Sender recovery](sender-recovery.md)                                                                                                                            | Restore only private status after reload. Verify code rotation and Secure key retry.              |
| [Transfer receipts](transfer-receipts.md) and [Burn after download](burn-after-download.md)                                                                      | Verify a successful save before permitting deletion. Test failed saves and replacement races.     |
| [Snap Copy Live](snap-copy-live.md) and [Snap Request](snap-request.md)                                                                                          | Require scoped access, revocation and isolation tests before enabling pairing or file collection. |
