# Snap Copy implementation proposal

This planning repository distinguishes the current transfer flow from proposed extensions.

**[Project suite handoff](handoffs/project-suite.md)** (2 January 2027) · [Roadmap](ROADMAP.md) · [SQLite WAL](handoffs/sqlite-wal.md) · [Feature decisions](FEATURES.md) · [HTTP](HTTP.md) · [WebSockets](WEBSOCKETS.md) · [Testing](TESTING.md) · [Operations](OPERATIONS.md)

[Privacy policy](PRIVACY.md) · [MIT license](LICENSE) · [Agent guide](AGENTS.md) · [Changelog](CHANGES.md)

Start with a familiar problem. You are filling out a form on a PC and need a photo from your phone.
Choose **Receive**, scan the QR code, select the photo and review it on the PC. Later, that same
connection can carry a scanned document or a pasted address. A shared event channel keeps the
gallery up to date across clients.

## Current implementation

The API, Web, Windows and Android use UUIDs and claims on every original download.
The [delivery contract](HTTP.md#receipts-and-burn) describes private receipts and burn.
Web restores sender-created transfers with rotating credentials. Reverse Copy ends
private access with the invitation. Chrome remains a design. Check the
[suite handoff](handoffs/project-suite.md) before deploying any client.

## Start here

1. Read the [first delivery milestone](ROADMAP.md#first-delivery). Two browser windows are enough to test the first complete flow.
2. Agree on the HTTP and WebSocket examples, including reconnection and permission tests. Check UUID-only file requests in every client.
3. Open the [individual handoff](handoffs/README.md) for your feature and client. Each handoff names the code to inspect, work order and release checks.

| Project                                                         | Responsibility                                                     | Implementation brief                                                                                                               |
| --------------------------------------------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| [API](https://github.com/ricardosaracino/snap-copy-api)         | Invitation claims, events, file policies and private collections   | [NestJS handoffs](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/README.md)                                   |
| [Web](https://github.com/ricardosaracino/snap-copy-web)         | Browser sender and receiver, live gallery, Paste and request pages | [Angular handoffs](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/README.md)                                  |
| [Android](https://github.com/ricardosaracino/snap-copy-android) | Scanner routing, Share, native sending and Lens                    | [Android handoffs](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/README.md)                              |
| [Windows](https://github.com/ricardosaracino/snap-copy-windows) | Receive into a folder, Explorer, clipboard and pairing             | [Windows handoffs](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/README.md)                              |
| [Chrome](https://github.com/ricardosaracino/snap-copy-chrome)   | Send one selected item from the browser                            | [Extension handoffs](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/README.md)                             |
| [Operations](https://github.com/ricardosaracino/snap-copy-ops)  | Upgrade routing, capacity, compatibility and rollback              | [Operations](OPERATIONS.md) · [Storage rollout](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md) |

Project handoffs are linked from `main`. This repository contains no deployable application. Refer to the [current web app](https://snapcopy.cc/)
and [v2 API specification](https://github.com/ricardosaracino/snap-copy-api/blob/main/openapi.yaml) for today's behaviour.

## What changes for users

| Goal                                                    | Proposed feature                                       |
| ------------------------------------------------------- | ------------------------------------------------------ |
| Move something from a phone to a PC without emailing it | [Reverse Copy](FEATURES.md#reverse-copy)               |
| See new files as they arrive                            | [Live gallery](FEATURES.md#live-gallery)               |
| Move a screenshot, text or link                         | [Snap Paste](FEATURES.md#snap-paste)                   |
| Share from another Android app                          | [Android Share](FEATURES.md#android-share)             |
| Send a corrected scan or multipage PDF                  | [Snap Lens](FEATURES.md#snap-lens)                     |
| Send a tab, link, image or selection                    | [Snap Copy Chrome](FEATURES.md#snap-copy-chrome)       |
| Keep two devices connected for several exchanges        | [Snap Copy Live](FEATURES.md#snap-copy-live)           |
| Collect files without exposing other submissions        | [Snap Request](FEATURES.md#snap-request)               |
| Restore the sender view after a reload                  | [Sender recovery](handoffs/sender-recovery.md)         |
| Understand which files a client reports saving          | [Transfer receipts](FEATURES.md#transfer-receipts)     |
| Remove a server copy after a confirmed download         | [Burn after download](FEATURES.md#burn-after-download) |
| Remove embedded photo details before sharing            | [Strip metadata](FEATURES.md#strip-metadata)           |

## Architecture decision

Use [SQLite with write-ahead logging](handoffs/sqlite-wal.md) for transfer access, per-file
expiry and the [client-supplied Secure manifest](handoffs/sqlite-wal.md#secure-manifest).
Identify each file with a [UUID](handoffs/sqlite-wal.md#file-uuids) and keep its filename
separate. Originals and previews stay on disk. The [roadmap](ROADMAP.md#sqlite-wal) covers
the [client transition](HTTP.md#client-transition). Every API deployment discards all
transfers and creates a fresh schema. Ordinary restarts preserve unexpired files.

Use a single versioned WebSocket connection per active client to signal changes. HTTPS carries files,
manifests, credentials, commands and authoritative state. Recover missed events with a fresh snapshot.
Avoid a permanent timer that requests a full listing from every open gallery.

Keep Standard and Secure Copy as the sharing modes. Keep scanning, pasting and sharing as ways to
choose input. A user can send a scan through a one-time transfer without opting into Live.

[How to contribute](CONTRIBUTING.md) · [Report a security concern](SECURITY.md)

## License

[MIT License](LICENSE) · Copyright © 2026–2027 Ricardo Saracino
