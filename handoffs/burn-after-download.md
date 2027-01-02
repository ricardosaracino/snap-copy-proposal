# Burn after download

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

## Current contract

Burn starts off. The write grant authorizes changes by file UUID. A protected file has
one exclusive claim. Confirming it removes server access to the original and previews
and records a receipt. Repeating confirmation with the same claim is safe. A cancelled
or failed operation before confirmation must release its claim.

Warn recipients before downloading. Web confirms at browser handoff, so cancelling the
browser save afterwards can still consume a file. Android and Windows confirm after
saving. Burn never removes an existing local copy.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/burn-after-download.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/burn-after-download.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/burn-after-download.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/burn-after-download.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/burn-after-download.md) · [Ops](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/burn-after-download.md)

## Verification

Check the current source and run both sharing modes before release.
Run [BA](../TESTING.md#scenarios) with disposable data.
