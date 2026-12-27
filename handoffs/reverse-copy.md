# Reverse Copy

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

**Proposed owners** — API and Web first, then Android and Windows

Depends on authorized receive scopes and the shared event channel.

Related work — [Shared WebSockets](websockets.md)

## Behaviour

**Receive** opens a waiting view on a PC. The API reserves an invitation for a limited time.
The PC keeps its private receiver grant. The QR opens the mobile upload page. The phone claims
the invitation when it is ready to send and keeps the only transfer write token. Display a short
matching code on both screens so users can check the intended connection. The PC must accept
the incoming connection before viewing or saving originals. Rejecting closes the invitation.

The phone can add files while its grant remains valid. Show the first completed file immediately.
**Done sending** closes the invitation for further additions. **Stop receiving** on the PC stops
new submissions and leaves accepted files subject to their existing deadlines. A stalled connection
does not prove the batch is complete. For Secure Copy, pass the key separately.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/ecosystem-handoff/handoffs/reverse-copy.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/ecosystem-handoff/handoffs/reverse-copy.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/ecosystem-handoff/handoffs/reverse-copy.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/ecosystem-handoff/handoffs/reverse-copy.md)

## Acceptance

Receive two phone files on the PC, reject a second claimant and verify the phone alone can write. A closed invitation cannot publish another file. See [case RC](../TESTING.md#scenarios).
