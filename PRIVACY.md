# Privacy in the Snap Copy proposal

Last updated: 2026-12-29

This repository contains design documents. It runs no transfer service and collects no files.
GitHub hosts public contributions. Remove personal information, credentials and live links
before opening an issue. See the [current Snap Copy policy](https://snapcopy.cc/privacy-policy)
for the running service. The practices below are requirements for planned features.

## Sharing and visibility

Standard Copy lets the service and people with the read link access the shared files.
Secure Copy encrypts content, filenames and supported previews on the device. The service
can still observe timing, transfer identifiers, byte sizes, counts and availability. Share
a key separately. A recipient can keep decrypted copies after a transfer expires.

## What each feature may use

| Feature                   | Information used                                                    | Boundary                                                                                                |
| ------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Reverse Copy and Live     | Invitations, short-lived membership, transfer references and expiry | No persistent device directory. Revoke session access when it ends.                                     |
| Live gallery              | Authorized subscription, revision and lifecycle                     | Keep file contents and names out of event frames.                                                       |
| Paste, Share and Chrome   | Only the text, URL, image or files explicitly selected              | No passive clipboard access, browser history, background page capture or automatic sending.             |
| Lens and metadata removal | Local working images, corrected exports and previews                | Remove temporary files. Explain what remains visible in the image or filename.                          |
| Requests                  | Owner permissions, submissions, sizes and deadlines                 | Only the owner can see the collection. Contributors must not see each other.                            |
| Receipts and burn         | Revision, claim, minimum result and time                            | Inform recipients before saving. No read tracking, identity claim or proof that a person opened a file. |

## Retention and control

Preserve per-file expiry. On the hosted service, the current normal window is up to one hour after
each upload completes. Invitations and pair sessions have their own shorter or bounded lifetimes.
Revoke consumed grants, clear local keys when locked, expire receipts with the transfer and remove
temporary files after use. Cleanup can follow access revocation. Local copies and browser history
are under the recipient's control.

The [SQLite WAL plan](handoffs/sqlite-wal.md) stores access digests, expiry, file references,
sizes and the validated Secure manifest, including its wrapped transfer key. Standard slugs
can reveal filenames. Keep raw tokens, passphrases and unwrapped keys out of storage. Restrict
the database, WAL, shared memory and migration copies to the service and authorized operators.
Never log manifest values or filenames. Remove the manifest with its transfer, restrict temporary
backup retention and prevent restored copies from reopening expired or deleted transfers.

Before enabling a feature, document new fields, hosting, access, retention, deletion, permission
prompts and any third-party processing in each affected product's privacy notice. Keep draft claims
out of live policies. Contact <support@snapcopy.cc> with privacy concerns.
