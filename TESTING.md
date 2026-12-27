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
| TR  | Run a confirmed file save, browser-only download, cancelled write and duplicate acknowledgement.                        | A single client report appears only for the saved revision. No name, identity or other recipient activity leaks.                                |
| BA  | Race two claims, abort midstream, expire a lease, replace a file and restart during cleanup.                            | Only the confirmed revision becomes unavailable. A stale receipt cannot remove a replacement. Direct and legacy reads enforce the policy.       |
| PL  | Pair, reject a third participant, send both ways, interrupt and reconnect, disconnect one member.                       | Each writer controls its own batches. Ended pairing cannot accept new offers. Past files retain their original deadlines.                       |
| SR  | Invite two contributors, use identical filenames, race the last storage slot and close intake during upload.            | Separate submissions, atomic limits, no cross-contributor listings, downloads, previews, events or deletions. Owner reads persist until expiry. |

## Release gates

- Run RC, LG, WS, TR and BA in both supported sharing modes. Include late manifest publication,
  a wrong key, a locked gallery and failed decryption. Never issue a receipt from a failed save.
- Cover browser to browser, browser to Android, Android to Windows, Windows to Android and Chrome
  to browser. Repeat with a legacy receiver for ordinary files. Unsupported policy features must
  fail safely and give the user a way forward.
- Test keyboard focus, accessible names, busy announcements, contrast, mobile layout, rotation,
  reduced motion and cancellation. Check that logs and captured network traces contain no private
  sample material in telemetry. Exercise the [operations rollback](OPERATIONS.md#rollback).
