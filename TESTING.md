# Cross-client acceptance plan

[Roadmap](ROADMAP.md) · [Feature handoffs](handoffs/README.md) · [Protocol](WEBSOCKETS.md)

Run against an isolated API and synthetic data. Capture the client build, mode, expected result,
actual result and any redacted failures. The cases below are planned tests. No implementation
has been certified by this proposal.

## Fixtures

Use two browser profiles, an Android device, Windows, a restricted Chrome profile and an older v2
client. Keep a zero-byte file, two different files with the same name and length, a text sample
with emoji and line breaks, a tagged test photograph with known orientation, a corrupt image and
a two-page scan. Use a controllable clock and a proxy that can reject upgrades or delay responses.

## Scenarios

| ID  | Exercise                                                                                                                     | Required observation                                                                                                                            |
| --- | ---------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| WS  | Subscribe, race a snapshot against a write, repeat an event, skip a revision, interrupt the socket and restart the API.      | Latest snapshot wins. No duplicate rows or idle list loop. A rejected upgrade leaves a usable refresh action.                                   |
| RC  | Claim a QR from two phones concurrently, reject once, try a fresh QR, then upload from the accepted phone.                   | One claim wins per QR. Rejected, expired and reused credentials fail. The PC can only read accepted files and close intake.                     |
| LG  | Select one item, start a download, add three items, replace one with equal-sized bytes, then delete and expire others.       | Preserve unchanged selections and active progress. New items stay out of the running batch. Replacements lose stale saved state.                |
| SP  | Paste a multiline URL, Unicode text, HTML and screenshot. Deny clipboard access.                                             | Render plain content only, preserve text, offer manual input and send nothing without confirmation.                                             |
| SM  | Clean a rotated, GPS-tagged photo and inspect the file plus all previews. Mix in an unsupported image.                       | Original remains unchanged. Output is correctly oriented and passes the tag allowlist. No silent fallback.                                      |
| AS  | Share one, several and repeated content URIs. Revoke one grant and rotate during review.                                     | Keep valid items once. Show the failure, preserve review and never upload automatically.                                                        |
| SL  | Scan two pages, retake the first, reorder, export, cancel an attempt and simulate low disk space.                            | The reviewed PDF opens in the intended order. Failed exports send nothing and working files are cleaned up.                                     |
| CH  | Send a selected paragraph and a link. Reject host permission for an image, restart the worker and close the review.          | Only approved content leaves the extension. No background retry, duplicate send or broad permission request.                                    |
| DB  | Run the [SQLite WAL recovery exercise](#sqlite-wal-recovery).                                                                | A restart preserves unexpired files. A deployment removes all previous transfers.                                                               |
| RCV | Reload both sender routes. Test leading zeros, five guesses, expiry, concurrent redemption, key retry and no remaining rows. | One redemption wins. No write grant, queued files, plaintext credentials or extended deadlines survive.                                         |
| TR  | Run a confirmed file save, browser-only download, cancelled write and duplicate acknowledgement.                             | A single client report appears only for the saved revision. No name, identity or other recipient activity leaks.                                |
| BA  | Race two claims, abort midstream, expire a lease, replace a file and restart during cleanup.                                 | Only the confirmed revision becomes unavailable. A stale receipt cannot remove a replacement. Direct and legacy reads enforce the policy.       |
| PL  | Pair, reject a third participant, send both ways, interrupt and reconnect, disconnect one member.                            | Each writer controls its own batches. Ended pairing cannot accept new offers. Past files retain their original deadlines.                       |
| SR  | Invite two contributors, use identical filenames, race the last storage slot and close intake during upload.                 | Separate submissions, atomic limits, no cross-contributor listings, downloads, previews, events or deletions. Owner reads persist until expiry. |

## SQLite WAL recovery

**DB · API and Ops.** Use disposable local storage. Install the current schema and exercise
Standard and Secure with the same transfer UUID. Include a pending and a published manifest,
two file deadlines, staging files and both populated and empty Reverse Copy sessions.

| Check       | Action                                                                                                | Required result                                                                                              |
| ----------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Installer   | Run once with three empty directories, then repeat without clearing the database.                     | The first run creates a schema and identity. The second fails without replacing either.                      |
| Startup     | Try missing, mismatched and unsupported databases in isolation.                                       | Startup fails without creating or resetting any storage.                                                     |
| Isolation   | Request a malformed file UUID and a valid one in the wrong transfer or mode. Try a wrong write token. | Reject malformed input, hide unrelated files and deny unauthorized changes.                                  |
| Replacement | Publish the same stored name twice in one transfer and once in another.                               | Each publication gets a new UUID. The old UUID cannot read or delete its replacement.                        |
| Clients     | Use Web, Windows and Android with the same fixtures. Download originals and supported previews.       | All requests use UUIDs. Secure decryption uses the encrypted filename.                                       |
| Expiry      | Renew access, restart, change retention and cross the first deadline.                                 | The first file expires on schedule. The second keeps its own deadline.                                       |
| Manifest    | Upload before publishing the manifest. Retry an identical object and a conflicting one.               | Read returns 404 while absent. Writes return 201, 204 and 409 respectively. Charge once.                     |
| Cleanup     | Race replacement with expiry, simulate unlink failure and retry.                                      | No new file is lost. Failed cleanup remains counted until removal.                                           |
| Restart     | Restart the same service with an active Receive session and valid files.                              | Existing receive writes and tickets fail. Files, previews, manifests and deadlines survive.                  |
| Deployment  | Redeploy the same build with unexpired files. Inspect all three roots before initialization.          | All roots are empty. A fresh identity and schema appear. Prior links fail and both modes accept new uploads. |
| Failure     | Simulate a bad path, a running API, failed cleanup and failed initialization.                         | Preflight blocks unsafe deletion. Any failure keeps the API offline until corrected.                         |
| Rollback    | Restore the prior supported build after new uploads and repeat the deployment reset.                  | Only a clean store opens. Neither build's previous transfers return.                                         |

Record aggregate counts, schema and engine versions, disk headroom, recovery timing and outcomes.
Use the [UUID checks](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md#file-uuid-checks) and [manifest checks](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md#secure-manifest-checks).
Exclude identifiers, grants, keys, filenames and manifest bodies from reports.

## Release gates

- Run RC, LG, WS, DB, TR and BA in both supported sharing modes. Include late manifest publication,
  a wrong key, a locked gallery and failed decryption. Never issue a receipt from a failed save.
- Cover browser to browser, browser to Android, Android to Windows, Windows to Android and Chrome
  to browser when the extension is available. Unsupported policy features must
  fail safely and give the user a way forward.
- Test keyboard focus, accessible names, busy announcements, contrast, mobile layout, rotation,
  reduced motion and cancellation. Check that logs and captured network traces contain no private
  sample material in telemetry. Exercise the [operations rollback](OPERATIONS.md#rollback).
