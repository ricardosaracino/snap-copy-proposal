# Feature decisions

[Roadmap](ROADMAP.md) · [HTTP operations](HTTP.md) · [WebSockets](WEBSOCKETS.md) · [Test cases](TESTING.md)

The current contracts cover WebSockets, SQLite WAL, sender recovery, receipts and burn.
The [roadmap](ROADMAP.md) separates upcoming features from today's Reverse Copy flow.
Preserve ordinary account-free transfers and individual file expiry. Use the same controls, keyboard actions, focus rules and error states across input methods.
Every new action that sends content must give the user a chance to review the destination and content.

Read the [handoff index](handoffs/README.md) for links to every participating project.

## Shared WebSockets

Use one authenticated foreground connection for change notifications across the ecosystem. Keep reads, commands and file bytes on HTTPS. Recover through versioned snapshots. No continuous polling.

[Full handoff](handoffs/websockets.md) · [API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/websockets.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/websockets.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/websockets.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/websockets.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/websockets.md)

## Reverse Copy

Today the private QR carries the write grant. Anyone with that QR can add and remove files
during the upload window. The following invitation and approval steps are proposed.

**Receive** opens a waiting view on a PC. The API reserves an invitation for a limited time.
The PC keeps its private receiver grant. The QR opens the mobile upload page. The phone claims
the invitation when it is ready to send and keeps the only transfer write token. Display a short
matching code on both screens so users can check the intended connection. The PC must accept
the incoming connection before viewing or saving originals. Rejecting closes the invitation.

[Full handoff](handoffs/reverse-copy.md) · [API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/reverse-copy.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/reverse-copy.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/reverse-copy.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/reverse-copy.md)

## Live gallery

Use the same gallery for an ordinary share, a reverse transfer and a Live delivery. Update new,
replaced, deleted and expired items without resetting the scroll position or interrupting downloads.
Keep the current selection for unchanged items. Mark later arrivals **New** and leave them outside
any batch already started. Handle a replacement as a different file revision even when the name
and size are unchanged. Offer **Refresh** whenever the socket is unavailable.

[Full handoff](handoffs/live-gallery.md) · [API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/live-gallery.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/live-gallery.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/live-gallery.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/live-gallery.md)

## Snap Paste

After an explicit Paste, show the exact text, URL or screenshot and its size. Preserve whitespace
and Unicode. Treat HTML as plain text or reject it. Do not open links, execute content or fetch a
URL automatically. Use a unique, neutral UTF-8 `.txt` filename or `.png` for screenshots. A file
extension alone never authorizes rendering. Validate type and bounded length before offering a
plain-text preview and **Copy**. Older clients can still save the original file.

[Full handoff](handoffs/snap-paste.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/snap-paste.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/snap-paste.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/snap-paste.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/snap-paste.md)

## Strip metadata

Offer **Remove photo metadata** before sending. Start with supported, single-frame JPEG and PNG.
Work on a copy, normalize orientation and remove tested EXIF, GPS, XMP, IPTC, comments, timestamps
and embedded thumbnails. Inspect final output, including any retained colour profile, against an
explicit allowlist. Create every preview from the cleaned copy. Encrypt only after cleaning.

[Full handoff](handoffs/strip-metadata.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/strip-metadata.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/strip-metadata.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/strip-metadata.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/strip-metadata.md)

## Android Share

Receive a single selection or multiple items from Gallery, Files or a text app. Review items and
rejected entries before choosing a new share, scanning an invitation or choosing a paired device.
Use the source app's temporary access. When access expires, ask for a fresh selection. Cancelling
returns to the originating task without creating a transfer.

[Full handoff](handoffs/android-share.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/android-share.md)

## Snap Lens

In the Android send flow, choose **Scan document**. Photograph one or more pages, adjust corners,
rotate, reorder, retake and review. Offer a corrected JPEG or a multipage PDF. Perform processing
on the phone, remove generated working files on completion or cancellation, and keep the source
unchanged. Show final size before sending. Offer file selection when camera access is unavailable.
OCR and cloud processing are outside the first release.

[Full handoff](handoffs/snap-lens.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/snap-lens.md)

## Snap Copy Chrome

Choose a tab address, link, selected text or accessible image through a browser action. Review the
exact payload and destination before upload. Share a temporary QR or link, with a paired device as
a later destination. Exclude automatic page scanning, browsing history and background capture.
See the [Chrome design](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/README.md) and [permission rationale](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/PERMISSIONS.md).

[Full handoff](handoffs/snap-copy-chrome.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/snap-copy-chrome.md)

## SQLite WAL

Store transfer access, file deadlines, filenames and Secure manifests in SQLite. Use a unique
[file UUID](handoffs/sqlite-wal.md#file-uuids) for requests and on-disk paths. Keep the transfer
link format, same-name replacement rules and client-side encryption. API deployments clear
previous shares and create the schema from scratch.

[Full handoff](handoffs/sqlite-wal.md) · [API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sqlite-wal.md) · [Ops](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md)

## Sender recovery

A sender-created transfer returns three different grants. Web keeps the recovery token in
the private sender URL fragment. Redeeming it rotates the write, receipt and recovery
tokens together. The old address stops working. This does not extend the deadline.
A Secure Copy sender must enter the original key again. Local queues cannot be recovered.

Windows checks and discards the recovery token. Reverse Copy uses a temporary invitation
and has no recovery grant. Never put sender credentials in a download URL or QR code.

## Transfer receipts

All original downloads require a claim. A sender uses the receipt bearer for private
status and a short-lived ticket for the `receipt` scope. Its changes include additions,
deletions and burn edits. A sender needs no second listing subscription. Reconcile over
HTTPS after each subscription or reconnection.

Web confirms after receiving and, if necessary, decrypting the file and requesting a
browser download. Android and Windows confirm after saving. A receipt identifies the
file, confirmation time and burn result. It cannot establish identity or prove that a
recipient kept or opened the file. Previews never count.

## Burn after download

Burn starts off. The write grant authorizes changes by file UUID. A protected file has
one exclusive claim. Confirming it removes server access to the original and previews
and records a receipt. Repeating confirmation with the same claim is safe. A cancelled
or failed operation before confirmation must release its claim.

Warn recipients before downloading. Web confirms at browser handoff, so cancelling the
browser save afterwards can still consume a file. Android and Windows confirm after
saving. Burn never removes an existing local copy.

## Snap Copy Live

Choose **Pair** and scan one temporary invitation. Both participants compare a code and approve.
Each device may send several batches in either direction. Give each batch its own transfer and sender
grant. The recipient gets a read reference after the sender offers the batch. Never reuse a peer's
write token. Sending and saving are deliberate actions even while paired.

[Full handoff](handoffs/snap-copy-live.md) · [API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/snap-copy-live.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/snap-copy-live.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/snap-copy-live.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/snap-copy-live.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/snap-copy-live.md)

## Snap Request

A requester selects a deadline, file count, byte budget and accepted types within the API's limits.
Share one upload-only link with multiple contributors. Each sees their own pending files, progress
and submission result. The requester sees accepted submissions grouped by batch and can close
collection, download individual items or remove them. Preserve same-name files independently.

[Full handoff](handoffs/snap-request.md) · [API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/snap-request.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/snap-request.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/snap-request.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/snap-request.md)
