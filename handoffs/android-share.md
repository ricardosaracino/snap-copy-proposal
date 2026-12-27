# Android Share integration

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [Privacy boundaries](../PRIVACY.md)

**Proposed owners** — Android

Requires the native sender queue. Share and picker inputs converge before validation.

Related work — [Reverse Copy](reverse-copy.md) · [Snap Paste](snap-paste.md)

## Behaviour

Receive a single selection or multiple items from Gallery, Files or a text app. Review items and
rejected entries before choosing a new share, scanning an invitation or choosing a paired device.
Use the source app's temporary access. When access expires, ask for a fresh selection. Cancelling
returns to the originating task without creating a transfer.

## Implementation by repository

[Android](https://github.com/ricardosaracino/snap-copy-android/blob/ecosystem-handoff/handoffs/android-share.md)

## Acceptance

Test single and multiple shares, duplicate content URIs, revoked grants, configuration changes and cancellation from the system share sheet. See [case AS](../TESTING.md#scenarios).
