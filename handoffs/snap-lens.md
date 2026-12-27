# Snap Lens

[All handoffs](README.md) · [Roadmap](../ROADMAP.md) · [Privacy boundaries](../PRIVACY.md)

**Proposed owners** — Android, with Web and Windows receiving ordinary files

Build on the Android sender and Reverse Copy.

Related work — [Reverse Copy](reverse-copy.md) · [Strip metadata](strip-metadata.md)

## Behaviour

In the Android send flow, choose **Scan document**. Photograph one or more pages, adjust corners,
rotate, reorder, retake and review. Offer a corrected JPEG or a multipage PDF. Perform processing
on the phone, remove generated working files on completion or cancellation, and keep the source
unchanged. Show final size before sending. Offer file selection when camera access is unavailable.
OCR and cloud processing are outside the first release.

## Implementation by repository

[Android](https://github.com/ricardosaracino/snap-copy-android/blob/ecosystem-handoff/handoffs/snap-lens.md)

## Acceptance

Scan two pages, change order, export and receive on a PC. Reject camera permission, cancel midway and simulate insufficient storage. Inspect cache cleanup. See [case SL](../TESTING.md#scenarios).
