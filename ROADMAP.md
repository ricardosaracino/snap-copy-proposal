# Delivery roadmap

[Proposal](README.md) · [Feature decisions](FEATURES.md) · [Acceptance tests](TESTING.md)

The milestones express dependencies. They do not assign release numbers or dates. Features stay
hidden on clients until the required server capabilities and client checks pass.

## First delivery

**Demonstrate Reverse Copy and live gallery in two browsers.** On a PC, open Receive. Scan with
a phone camera, review two files and send. Download the first while the second is still uploading.
Disconnect the PC, add another image and reconnect. The gallery should show all three exactly once
and keep the first file's saved state wherever the client can verify it.

| Order | Owner              | Work item                                                                                                                  | Exit condition                                                                                                     |
| ----- | ------------------ | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| 1     | API and Web        | Agree on [HTTP](HTTP.md) and [event](WEBSOCKETS.md) fixtures. Define capability flags, file revisions and terminal states. | Fixtures cover Standard, Secure, duplicate claims, missing events and empty listings.                              |
| 2     | API                | Add expiring invitations, atomic claim, ticket exchange and events after successful writes.                                | Only one phone can claim. The PC has read capability. No token enters the QR except the one-use invitation secret. |
| 3     | Operations and Web | Stage the upgrade route, explicit source policy and socket lifecycle.                                                      | A real upgrade through the proxy returns 101. Blocked upgrades fall back to manual refresh.                        |
| 4     | Web                | Reuse Upload and Download, present the waiting QR, reconcile incoming items and show retry states.                         | The two-browser exercise passes without periodic list requests. Existing QR shares still work.                     |
| 5     | API and Web        | Repeat in Secure mode with the existing manifest and local key entry.                                                      | Missing, delayed and invalid manifests never reveal plaintext or trigger a Standard retry.                         |

## Work that can proceed independently

| Track            | Prerequisite                                                | Check before release                                                                                                                         |
| ---------------- | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Snap Paste       | Existing upload queue and explicit review                   | Round-trip text, links and screenshots. Deny clipboard access and use manual paste.                                                          |
| Strip metadata   | Shared sample files and an agreed list of supported formats | Reopen the outgoing copy and preview, inspect tags and compare orientation.                                                                  |
| Snap Copy Chrome | v2 Standard upload contract and Paste file conventions      | Run the [extension checklist](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/TESTING.md) with restricted browser permissions. |

## After the browser flow

1. **Native receiving and sending.** Windows accepts incoming originals with a reviewed destination.
   Android first opens validated invitations in a browser, then gains its own upload queue and Share
   target. Release native Secure support per direction after cross-client fixture tests.
2. **Snap Lens.** Build on Android sending. Verify local editing, PDF creation, cancellation and cleanup.
   Windows and Web receive the resulting ordinary file.
3. **Transfer receipts.** Add per-file confirmation on clients with reliable save feedback. Bind each
   receipt to the file revision. Prove the behaviour with browsers that can only launch a download.
4. **Burn after download.** Gate the option on an enforceable server policy, exclusive claims, restart
   recovery and truthful status text. Clients without confirmed saving must receive an actionable error.
5. **Snap Copy Live.** Reuse invitation validation and event transport for temporary, approved,
   two-way sessions. Test reconnect, a rejected third member and unlink while a file is in flight.
6. **Snap Request.** Build a separate collection permission model after storage and abuse limits are
   agreed. It can progress alongside Live. Require isolation tests before opening public links.

## Decisions that need evidence

| Question                          | Proposed starting point                                                          | Evidence to collect                                                          |
| --------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| How long should a QR stay open?   | Five minutes to claim, measured by the API                                       | Measure normal scan and selection time on a slow phone.                      |
| How long should pairing last?     | End after 15 minutes of user inactivity or one hour total, whichever comes first | Simulate a backgrounded device, a long upload and a forgotten session.       |
| What happens without WebSockets?  | Manual refresh plus one snapshot on reconnect or foreground                      | Test a proxy that rejects every upgrade and measure HTTP requests.           |
| Which formats can be cleaned?     | Start with tested JPEG and PNG files                                             | Compare representative phone images, orientation, colour, size and fidelity. |
| What if an invited phone reloads? | Offer a new invitation if the in-memory grant was lost                           | Verify that a second claim never restores a previous writer.                 |

Do not promote a milestone solely because a dependency merged. Update the affected privacy copy,
screenshots, accessibility checks and release notes once behaviour changes. Keep an old client in
the release test matrix and rehearse [rollback](OPERATIONS.md#rollback) before enabling a new policy.
