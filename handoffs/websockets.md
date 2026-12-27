# Shared WebSockets

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [WebSocket protocol](../WEBSOCKETS.md) · [Operations](../OPERATIONS.md)

**Proposed owners** — API, Web, Android, Windows and Chrome

Implement the shared transport before enabling any live views.

## Behaviour

Use one authenticated foreground connection for change notifications across the ecosystem. Keep reads, commands and file bytes on HTTPS. Recover through versioned snapshots. No continuous polling.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/ecosystem-handoff/handoffs/websockets.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/ecosystem-handoff/handoffs/websockets.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/ecosystem-handoff/handoffs/websockets.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/ecosystem-handoff/handoffs/websockets.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/websockets.md)

## Acceptance

Connect two clients, commit an upload, disconnect one client and verify recovery with an HTTP snapshot. Reject a reused ticket and an expired grant. See [case WS](../TESTING.md#scenarios).
