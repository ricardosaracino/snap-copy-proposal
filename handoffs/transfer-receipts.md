# Transfer receipts

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

## Current contract

All original downloads require a claim. A sender uses the receipt bearer for private
status and a short-lived ticket for the `receipt` scope. Its changes include additions,
deletions and burn edits. A sender needs no second listing subscription. Reconcile over
HTTPS after each subscription or reconnection.

Web confirms after receiving and, if necessary, decrypting the file and requesting a
browser download. Android and Windows confirm after saving. A receipt identifies the
file, confirmation time and burn result. It cannot establish identity or prove that a
recipient kept or opened the file. Previews never count.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/transfer-receipts.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/transfer-receipts.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/transfer-receipts.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/transfer-receipts.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/transfer-receipts.md) · [Ops](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/transfer-receipts.md)

## Verification

Check the current source and run both sharing modes before release.
Run [TR](../TESTING.md#scenarios) with disposable data.
