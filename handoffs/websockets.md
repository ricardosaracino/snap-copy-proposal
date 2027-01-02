# Shared WebSockets

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [WebSocket protocol](../WEBSOCKETS.md) · [Operations](../OPERATIONS.md)

**Owners** — API, Web, Android and Windows. Chrome remains planned.

The three active scopes are receive, transfer and receipt. Use the linked protocol for ticket lifetimes and refresh behavior.

## Behaviour

Use one authenticated foreground connection for change notifications across the ecosystem. Keep reads, commands and file bytes on HTTPS. Refresh through the current HTTP endpoints after subscribing. Healthy sockets require no polling.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/websockets.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/main/handoffs/websockets.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/main/handoffs/websockets.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/main/handoffs/websockets.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/websockets.md)

## Acceptance

Connect two clients, commit an upload, disconnect one client and verify recovery with an HTTP snapshot. Reject a reused ticket and an expired grant. See [case WS](../TESTING.md#scenarios).
