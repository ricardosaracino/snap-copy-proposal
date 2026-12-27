# Snap Copy Chrome

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [Permissions](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/PERMISSIONS.md) · [Release checklist](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/TESTING.md)

**Proposed owners** — Chrome

Start with the Standard v2 contract and explicit review. Pairing is optional.

Related work — [Snap Paste](snap-paste.md)

## Behaviour

Choose a tab address, link, selected text or accessible image through a browser action. Review the
exact payload and destination before upload. Share a temporary QR or link, with a paired device as
a later destination. Exclude automatic page scanning, browsing history and background capture.
See the [Chrome design](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/README.md) and [permission rationale](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/PERMISSIONS.md).

## Implementation by repository

[Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/snap-copy-chrome.md)

## Acceptance

Send one tab link and one selection. Deny image access, close the view and restart the worker. Never send an unreviewed payload. See [case CH](../TESTING.md#scenarios).
