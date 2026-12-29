# Burn after download

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

**Proposed owners** — API, Web, Android, Windows and Chrome

Depends on [storage recovery checks](../TESTING.md#sqlite-wal-recovery), the receipt contract and server-enforced exclusive claims.

Related work — [SQLite WAL](sqlite-wal.md) · [Transfer receipts](transfer-receipts.md)

## Behaviour

Explain before sending that each original becomes unavailable on the server after the first
confirmed save. Display availability, a temporary busy state while another client has a claim,
and a clear terminal state. Browsing the gallery, viewing thumbnails, failing decryption, cancelling
or losing a network connection never confirms a save. A partial batch consumes only confirmed items.

Keep the regular expiration deadline as a backstop. A recipient can keep local copies. A failed or
withheld confirmation may allow another attempt after a lease expires. Avoid promises of exactly one
copy, guaranteed erasure or access by a particular person.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/burn-after-download.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/burn-after-download.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/burn-after-download.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/burn-after-download.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/burn-after-download.md)

## Acceptance

Race two readers, abort one, confirm a retry and replay the old confirmation after a replacement. Only the confirmed revision becomes unavailable. See [case BA](../TESTING.md#scenarios).
