# Snap Copy Live

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

**Proposed owners** — API, Web, Android, Windows and Chrome

Reuse the invitation mechanism and authenticated event connection.

Related work — [Shared WebSockets](websockets.md) · [Reverse Copy](reverse-copy.md)

## Behaviour

Choose **Pair** and scan one temporary invitation. Both participants compare a code and approve.
Each device may send several batches in either direction. Give each batch its own transfer and sender
grant. The recipient gets a read reference after the sender offers the batch. Never reuse a peer's
write token. Sending and saving are deliberate actions even while paired.

A temporary interruption shows **Reconnecting**. Restore the session only while the membership
remains valid. End it on disconnect by choice, inactivity or the absolute deadline. End both members'
access to new offers, clear in-memory session credentials and preserve existing transfer deadlines.
Ending a session cannot revoke a download link someone has already copied.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/ecosystem-handoff/handoffs/snap-copy-live.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/ecosystem-handoff/handoffs/snap-copy-live.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/ecosystem-handoff/handoffs/snap-copy-live.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/ecosystem-handoff/handoffs/snap-copy-live.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/snap-copy-live.md)

## Acceptance

Approve two devices once, send in both directions, reconnect one and reject a third device. Ending the session stops new offers. See [case PL](../TESTING.md#scenarios).
