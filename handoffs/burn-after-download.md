# Burn after download

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

**Proposed owners** — API, Web, Android, Windows, Chrome and Ops

Depends on the receipt contract and server-enforced exclusive claims.

Related work — [Transfer receipts](transfer-receipts.md)

## Behaviour

Burn defaults off. A sender can toggle **Burn all** and individual fire icons. Apply the setting before publication for queued files. Lock changes during a claim. Explain that only a confirmed save removes the server copy. Unsupported clients must decline protected originals.

After saving, use **Burning** in the pending colour and show burning and burned counts. Retry an uncertain confirmation with the same claim. Once deletion is confirmed, remove the row and preview on both sides. Keep the totals and completion summary even for an empty list. Never delete the saved destination.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/burn-after-download.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/burn-after-download.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/burn-after-download.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/burn-after-download.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/burn-after-download.md) · [Ops](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/burn-after-download.md)

## Acceptance

Race two readers, abort one, confirm a retry and replay the old confirmation after a replacement. Only the confirmed revision becomes unavailable. See [case BA](../TESTING.md#scenarios).
