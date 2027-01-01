# Sender recovery

[All handoffs](README.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

## Goal

A transfer UUID identifies the session. A random six-digit code restores read-only status for up to ten minutes, capped by transfer expiry. Rotate it on use without extending its lifetime. Five bad guesses disable recovery only. Never expose the code in a URL, QR, log or persistent client storage.

Secure Copy still requires the original key for local decryption. A code cannot restore write access, queued files, previews or keys. Keep the current writer independent of the status grant.

## Next steps

Start with [HTTP](../HTTP.md#sender-recovery) and the [test scenarios](../TESTING.md#scenarios). Coordinate API and Web first. Require independent native and extension checks before marking those clients supported.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sender-recovery.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/sender-recovery.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/sender-recovery.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/sender-recovery.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/sender-recovery.md) · [Ops](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sender-recovery.md)

## Verification

Planned. The current baseline has no sender recovery flow. Run [RCV](../TESTING.md#scenarios) against both Standard and Secure Copy before rollout.
