# Live gallery

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

**Proposed owners** — API, Web, Android and Windows

Requires versioned snapshots and transfer events.

Related work — [Shared WebSockets](websockets.md)

## Behaviour

Use the same gallery for an ordinary share, a reverse transfer and a Live delivery. Update new,
replaced, deleted and expired items without resetting the scroll position or interrupting downloads.
Keep the current selection for unchanged items. Mark later arrivals **New** and leave them outside
any batch already started. Handle a replacement as a different file revision even when the name
and size are unchanged. Offer **Refresh** whenever the socket is unavailable.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/ecosystem-handoff/handoffs/live-gallery.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/ecosystem-handoff/handoffs/live-gallery.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/ecosystem-handoff/handoffs/live-gallery.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/ecosystem-handoff/handoffs/live-gallery.md)

## Acceptance

Add, replace and remove files while one is saving. Preserve progress, selection and scroll for unchanged revisions. Rejoin after a missed event. See [case LG](../TESTING.md#scenarios).
