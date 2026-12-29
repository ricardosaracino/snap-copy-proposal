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
| DB  | Perform the [SQLite WAL recovery exercise](#sqlite-wal-recovery) on a staging host.                                     | Upgrades preserve state and consumed revisions remain inaccessible after restart.                                                               |
| TR  | Run a confirmed file save, browser-only download, cancelled write and duplicate acknowledgement.                        | A single client report appears only for the saved revision. No name, identity or other recipient activity leaks.                                |
| BA  | Race two claims, abort midstream, expire a lease, replace a file and restart during cleanup.                            | Only the confirmed revision becomes unavailable. A stale receipt cannot remove a replacement. Direct and legacy reads enforce the policy.       |
| PL  | Pair, reject a third participant, send both ways, interrupt and reconnect, disconnect one member.                       | Each writer controls its own batches. Ended pairing cannot accept new offers. Past files retain their original deadlines.                       |
| SR  | Invite two contributors, use identical filenames, race the last storage slot and close intake during upload.            | Separate submissions, atomic limits, no cross-contributor listings, downloads, previews, events or deletions. Owner reads persist until expiry. |

## SQLite WAL recovery

**DB · API and Ops.** Run against disposable storage on one host. Use synthetic records for
the storage milestone, then repeat with real client flows for receipts and burn. Exercise both
Standard and Secure modes. Preserve a baseline transfer created before database initialization.

| Check         | Test action                                                                                  | Pass condition                                                                                                                                                                                                              |
| ------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bootstrap     | Start fresh, rerun migrations, interrupt an upgrade and try a missing or future database     | First install is explicit. Startup either restores a compatible schema or blocks access safely.                                                                                                                             |
| Concurrency   | Race two independent claims, hold a write lock, cancel a stream and expire a lease           | One burn claimant wins. Waits are bounded. An incomplete save never consumes a revision.                                                                                                                                    |
| Recovery      | Stop before confirmation commit, then separately after commit before reply and before unlink | No false success before commit. After commit, replay returns the same response, exactly one receipt exists and a burned original and its previews stay unavailable. A receipt alone leaves the file available until expiry. |
| Replacement   | Upload a different file of equal size under the same name and retry an older acknowledgement | The replacement survives stale acknowledgements and deferred deletion.                                                                                                                                                      |
| Capacity      | Simulate disk full, denied permissions and delayed checkpoints                               | No successful acknowledgement of an uncommitted result. Failed disposal stays charged and recoverable.                                                                                                                      |
| Rollback      | Rehearse an isolated restore from before a confirmed burn                                    | Prevent stale protected reads. A compatible recovery path preserves all known revocations.                                                                                                                                  |
| Compatibility | Restart with an ordinary transfer and a populated Reverse Copy transfer                      | Original deadlines persist. Existing files remain readable while Reverse Copy writes end. No private settings appear in public responses.                                                                                   |

Record the build, SQLite runtime, schema version, observed outcomes and cleanup result without
tokens or filenames. Complete the [Ops checklist](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md)
before enabling policies.

## Release gates

- Run RC, LG, WS, DB, TR and BA in both supported sharing modes. Include late manifest publication,
  a wrong key, a locked gallery and failed decryption. Never issue a receipt from a failed save.
- Cover browser to browser, browser to Android, Android to Windows, Windows to Android and Chrome
  to browser. Repeat with a legacy receiver for ordinary files. Unsupported policy features must
  fail safely and give the user a way forward.
- Test keyboard focus, accessible names, busy announcements, contrast, mobile layout, rotation,
  reduced motion and cancellation. Check that logs and captured network traces contain no private
  sample material in telemetry. Exercise the [operations rollback](OPERATIONS.md#rollback).
