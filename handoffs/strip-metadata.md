# Strip metadata

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [Privacy boundaries](../PRIVACY.md)

**Proposed owners** — Web, Android, Windows and Chrome

Needs a shared fixture set and a tested format allowlist.

## Behaviour

Offer **Remove photo metadata** before sending. Start with supported, single-frame JPEG and PNG.
Work on a copy, normalize orientation and remove tested EXIF, GPS, XMP, IPTC, comments, timestamps
and embedded thumbnails. Inspect final output, including any retained colour profile, against an
explicit allowlist. Create every preview from the cleaned copy. Encrypt only after cleaning.

Indicate formats that cannot be cleaned. Block those items until the user skips them or explicitly
chooses to share the original. Disclose possible file size, colour and quality changes. Embedded
metadata removal cannot hide a revealing filename, visible address or text in the image.

## Implementation by repository

[Web](https://github.com/ricardosaracino/snap-copy-web/blob/ecosystem-handoff/handoffs/strip-metadata.md) · [Android](https://github.com/ricardosaracino/snap-copy-android/blob/ecosystem-handoff/handoffs/strip-metadata.md) · [Windows](https://github.com/ricardosaracino/snap-copy-windows/blob/ecosystem-handoff/handoffs/strip-metadata.md) · [Chrome](https://github.com/ricardosaracino/snap-copy-chrome/blob/main/handoffs/strip-metadata.md)

## Acceptance

Use a rotated GPS-tagged JPEG, PNG and an unsupported file. Inspect outbound bytes and preview tags. Verify originals are intact and failures require a decision. See [case SM](../TESTING.md#scenarios).
