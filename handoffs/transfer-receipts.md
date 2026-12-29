# Transfer receipts

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

**Proposed owners** — API, Web, Android, Windows and Chrome

Requires [storage recovery checks](../TESTING.md#sqlite-wal-recovery), revision-bound delivery claims and private sender status.

Related work — [SQLite WAL](sqlite-wal.md) · [Shared WebSockets](websockets.md)

## Behaviour

Offer per-file receipts as an opt-in on supported transfers. Tell the recipient what the sender
can see. Show **Available**, **Download started**, **Save confirmed** or **No confirmation** according
to the evidence in [the policy contract](../HTTP.md#receipts-and-burn). A browser handing bytes to its
download manager cannot confirm disk persistence. A confirmation is a client report. It does not
identify who received a file or prove that anyone opened it.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/transfer-receipts.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/transfer-receipts.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/transfer-receipts.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/transfer-receipts.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/transfer-receipts.md)

## Acceptance

Distinguish save success, download-manager dispatch, failed decryption, interrupted write and duplicate confirmation. Only one verified client acknowledgement counts. See [case TR](../TESTING.md#scenarios).
