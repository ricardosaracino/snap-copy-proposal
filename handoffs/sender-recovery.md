# Sender recovery

[All handoffs](README.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

## Current contract

A sender-created transfer returns three different grants. Web keeps the recovery token in
the private sender URL fragment. Redeeming it rotates the write, receipt and recovery
tokens together. The old address stops working. This does not extend the deadline.
A Secure Copy sender must enter the original key again. Local queues cannot be recovered.

Windows checks and discards the recovery token. Reverse Copy uses a temporary invitation
and has no recovery grant. Never put sender credentials in a download URL or QR code.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sender-recovery.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/sender-recovery.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/sender-recovery.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/sender-recovery.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/sender-recovery.md) · [Ops](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sender-recovery.md)

## Verification

Check the current source and run both sharing modes before release.
Run [RCV](../TESTING.md#scenarios) with disposable data.
