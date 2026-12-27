# Snap Paste

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [Privacy boundaries](../PRIVACY.md)

**Proposed owners** — Web, Android, Windows and Chrome

Uses ordinary v2 files and the local review queue. Pairing is optional.

## Behaviour

After an explicit Paste, show the exact text, URL or screenshot and its size. Preserve whitespace
and Unicode. Treat HTML as plain text or reject it. Do not open links, execute content or fetch a
URL automatically. Use a unique, neutral UTF-8 `.txt` filename or `.png` for screenshots. A file
extension alone never authorizes rendering. Validate type and bounded length before offering a
plain-text preview and **Copy**. Older clients can still save the original file.

When clipboard access is denied, allow manual paste or a file picker. Keep key entry separate.
Do not listen to clipboard changes, sync in the background or insert content into another app.
Copying text does not count as a confirmed file save.

## Implementation by repository

[Web](https://github.com/ricardosaracino/snap-copy-web/blob/ecosystem-handoff/handoffs/snap-paste.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/ecosystem-handoff/handoffs/snap-paste.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/ecosystem-handoff/handoffs/snap-paste.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/snap-paste.md)

## Acceptance

Round-trip Unicode text, multiline code, a link and a screenshot. Deny clipboard access and confirm manual fallback. Cancel without a network write. See [case SP](../TESTING.md#scenarios).
