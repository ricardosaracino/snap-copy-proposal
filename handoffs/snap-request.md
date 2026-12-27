# Snap Request

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [HTTP contract](../HTTP.md) · [Event protocol](../WEBSOCKETS.md)

**Proposed owners** — API and Web first, then native entry points

Requires isolated owner and contributor grants, independent storage limits and owner events.

Related work — [Shared WebSockets](websockets.md)

## Behaviour

A requester selects a deadline, file count, byte budget and accepted types within the API's limits.
Share one upload-only link with multiple contributors. Each sees their own pending files, progress
and submission result. The requester sees accepted submissions grouped by batch and can close
collection, download individual items or remove them. Preserve same-name files independently.

Show **This request is closed** after revocation or expiry. Keep accepted files available to the owner
until each file expires or is removed. Disclose the retention limit before creating a request.
Start with explicitly labelled Standard collection. Offer Secure collection only after a reviewed
multi-contributor design can keep contributors isolated. Never silently change modes.

## Implementation by repository

[API](https://github.com/ricardosaracino/snap-copy-api/blob/ecosystem-handoff/handoffs/snap-request.md) · [Web](https://github.com/ricardosaracino/snap-copy-web/blob/ecosystem-handoff/handoffs/snap-request.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/ecosystem-handoff/handoffs/snap-request.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/ecosystem-handoff/handoffs/snap-request.md)

## Acceptance

Two contributors submit the same filename. Verify neither sees the other, the owner receives both and closing intake prevents further publication. See [case SR](../TESTING.md#scenarios).
