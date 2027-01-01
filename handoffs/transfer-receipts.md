# Transfer receipts

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

**Proposed owners** — API, Web, Android, Windows, Chrome and Ops

Requires revision-bound delivery claims and private sender status.

Related work — [Shared WebSockets](websockets.md)

## Behaviour

Deliver receipts together with [burn after download](burn-after-download.md) and [sender recovery](sender-recovery.md). Inform recipients before saving. Count each file UUID once after a complete original response and a client report of successful verification, write and close. Never count a preview, browser dispatch, cancellation or failed save. A receipt cannot prove identity or viewing.

Show **Transferred** and a transferred count on the sender. Keep the status grant separate from write access. Use `receipt.changed` for private snapshot refresh and `transfer.changed` for listing refresh. Reconcile on reconnect. Keep only the file UUID, time and burn result after consumption, until transfer expiry.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/transfer-receipts.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/transfer-receipts.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/transfer-receipts.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/transfer-receipts.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/transfer-receipts.md) · [Ops](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/transfer-receipts.md)

## Acceptance

Distinguish save success, download-manager dispatch, failed decryption, interrupted write and duplicate confirmation. Only one verified client acknowledgement counts. See [case TR](../TESTING.md#scenarios).
