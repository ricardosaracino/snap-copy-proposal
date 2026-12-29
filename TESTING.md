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

| ID  | Exercise                                                                                                                | Required observation                                                                                                                            |
| --- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| WS  | Subscribe, race a snapshot against a write, repeat an event, skip a revision, interrupt the socket and restart the API. | Latest snapshot wins. No duplicate rows or idle list loop. A rejected upgrade leaves a usable refresh action.                                   |
| RC  | Claim a QR from two phones concurrently, reject once, try a fresh QR, then upload from the accepted phone.              | One claim wins per QR. Rejected, expired and reused credentials fail. The PC can only read accepted files and close intake.                     |
| LG  | Select one item, start a download, add three items, replace one with equal-sized bytes, then delete and expire others.  | Preserve unchanged selections and active progress. New items stay out of the running batch. Replacements lose stale saved state.                |
| SP  | Paste a multiline URL, Unicode text, HTML and screenshot. Deny clipboard access.                                        | Render plain content only, preserve text, offer manual input and send nothing without confirmation.                                             |
| SM  | Clean a rotated, GPS-tagged photo and inspect the file plus all previews. Mix in an unsupported image.                  | Original remains unchanged. Output is correctly oriented and passes the tag allowlist. No silent fallback.                                      |
| AS  | Share one, several and repeated content URIs. Revoke one grant and rotate during review.                                | Keep valid items once. Show the failure, preserve review and never upload automatically.                                                        |
| SL  | Scan two pages, retake the first, reorder, export, cancel an attempt and simulate low disk space.                       | The reviewed PDF opens in the intended order. Failed exports send nothing and working files are cleaned up.                                     |
| CH  | Send a selected paragraph and a link. Reject host permission for an image, restart the worker and close the review.     | Only approved content leaves the extension. No background retry, duplicate send or broad permission request.                                    |
| DB  | Run the [SQLite WAL recovery exercise](#sqlite-wal-recovery).                                                           | Access, expiry, Secure Copy and storage accounting survive migration and restart.                                                               |
| TR  | Run a confirmed file save, browser-only download, cancelled write and duplicate acknowledgement.                        | A single client report appears only for the saved revision. No name, identity or other recipient activity leaks.                                |
| BA  | Race two claims, abort midstream, expire a lease, replace a file and restart during cleanup.                            | Only the confirmed revision becomes unavailable. A stale receipt cannot remove a replacement. Direct and legacy reads enforce the policy.       |
| PL  | Pair, reject a third participant, send both ways, interrupt and reconnect, disconnect one member.                       | Each writer controls its own batches. Ended pairing cannot accept new offers. Past files retain their original deadlines.                       |
| SR  | Invite two contributors, use identical filenames, race the last storage slot and close intake during upload.            | Separate submissions, atomic limits, no cross-contributor listings, downloads, previews, events or deletions. Owner reads persist until expiry. |

## SQLite WAL recovery

**DB · API and Ops.** Run against isolated local storage and a disposable database. Create
Standard and Secure transfers with the same UUID before migration. Include a pending manifest,
a published manifest, two files with different deadlines and populated and empty Reverse Copy
sessions. Use the existing client and preserve original keys privately for the exercise.

| Check         | Action                                                                                                                                           | Pass condition                                                                                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Import        | Interrupt migration, rerun it, then try a missing database and a newer schema.                                                                   | No duplicate charges or reset deadlines. Unknown or missing state cannot silently initialize.                                                                  |
| File identity | Import files with and without UUIDs. Force a duplicate UUID across transfers and restart twice.                                                  | Existing IDs survive. New files have unique UUIDs. Conflicts cannot overwrite another file.                                                                    |
| Replacement   | Publish the same stored name twice in one transfer and once in another. Try to read or delete with the first UUID.                               | One current row per transfer and name. Each new publication has a distinct UUID. Stale requests return `404` and leave both current files intact.              |
| Isolation     | Test a malformed UUID and a valid UUID under the wrong transfer or mode.                                                                         | Malformed requests return `400`. Unrelated files return `404`. Write authorization is still enforced.                                                          |
| File paths    | Interrupt an import after moving the original but before its previews. Resume twice.                                                             | The recorded mapping is reused. Both previews, bytes, deadlines and accounting agree.                                                                          |
| Clients       | Mix old and updated clients. Test Web and Windows uploads, Web and Android downloads, previews, deletion and Secure Reverse Copy.                | Upload and listing UUIDs agree. Existing links work. Clients decrypt using the encrypted filename. The manifest is unchanged.                                  |
| Access        | Exercise the existing tokens in each mode, anonymous reads, a wrong token and a status check.                                                    | Modes stay isolated. Only eligible successful requests renew. After expiry old credentials cannot reopen access.                                               |
| File expiry   | Renew a transfer, restart and change retention. Test on each side of the original file deadline.                                                 | Existing deadlines stay fixed. Lists, previews and new downloads exclude expired files before cleanup.                                                         |
| Manifest      | Read the imported JSON and unlock the original with the current client. Publish a late manifest and retry with reordered and conflicting values. | Preserve plaintext results on the client, one compact value and one charge. Observe `404` before publication, `201`, `204`, `409` and a successful `200` read. |
| Validation    | Import malformed data. Attempt invalid, oversized and unauthorized writes. Test file and manifest uploads in both orders.                        | No damaged value is overwritten. Failed publication keeps its reservation. No Standard transfer has a manifest.                                                |
| Cleanup       | Race same-name replacement with expiry, simulate unlink failure, restart and retry.                                                              | Only the intended bytes are retired. Failed removals stay charged. One file expiring leaves the manifest available to the others.                              |
| Reverse Copy  | Restart during a session and try the old write token and ticket.                                                                                 | Writes stay closed, unused tickets fail, populated transfers remain readable and empty transfers are reclaimed.                                                |
| Recovery      | Rehearse rollback before reopening, then simulate failure after a successful upload or deletion.                                                 | Recover matching files and metadata. No deleted access returns and no current uploads disappear.                                                               |

Record aggregate counts, schema and engine versions, disk headroom, recovery timing and outcomes.
Use the [UUID checks](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md#file-uuid-checks) and [manifest checks](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md#secure-manifest-checks).
Exclude identifiers, grants, keys, filenames and manifest bodies from reports.

## Release gates

- Run RC, LG, WS, DB, TR and BA in both supported sharing modes. Include late manifest publication,
  a wrong key, a locked gallery and failed decryption. Never issue a receipt from a failed save.
- Cover browser to browser, browser to Android, Android to Windows, Windows to Android and Chrome
  to browser. Repeat with a legacy receiver for ordinary files. Unsupported policy features must
  fail safely and give the user a way forward.
- Test keyboard focus, accessible names, busy announcements, contrast, mobile layout, rotation,
  reduced motion and cancellation. Check that logs and captured network traces contain no private
  sample material in telemetry. Exercise the [operations rollback](OPERATIONS.md#rollback).
