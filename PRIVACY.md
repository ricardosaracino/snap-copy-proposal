# Snap Copy Proposal Privacy Policy

Last updated: 2026-12-30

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

| Feature                   | Information used                                                                   | Boundary                                                                                                |
| ------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Reverse Copy and Live     | Invitations, short-lived membership, transfer references and expiry                | No persistent device directory. Revoke session access when it ends.                                     |
| Live gallery              | Authorized subscription, revision and lifecycle                                    | Keep file contents and names out of event frames.                                                       |
| Paste, Share and Chrome   | Only the text, URL, image or files explicitly selected                             | No passive clipboard access, browser history, background page capture or automatic sending.             |
| Lens and metadata removal | Local working images, corrected exports and previews                               | Remove temporary files. Explain what remains visible in the image or filename.                          |
| Requests                  | Owner permissions, submissions, sizes and deadlines                                | Only the owner can see the collection. Contributors must not see each other.                            |
| Sender recovery           | Protected code verifier, attempt count, original deadline and receipt grant digest | Never log the code. Rotate it on redemption. Require the original Secure key on the client.             |
| Receipts and burn         | Revision, claim, minimum result and time                                           | Inform recipients before saving. No read tracking, identity claim or proof that a person opened a file. |

## Retention and control

Preserve per-file expiry. On the hosted service, the current normal window is up to one hour after
each upload completes. Invitations and pair sessions have their own shorter or bounded lifetimes.
Revoke consumed grants, clear local keys when locked, expire receipts with the transfer and remove
temporary files after use. Cleanup can follow access revocation. Local copies and browser history
are under the recipient's control.

The [SQLite WAL plan](handoffs/sqlite-wal.md) stores access digests, deadlines, file UUIDs,
sizes and the validated Secure manifest, including its wrapped transfer key. File UUIDs are
independent of filenames. SQLite stores the exact Standard name and only the encrypted name
for Secure files.

Keep raw tokens, passphrases and unwrapped keys out of storage. Restrict database files and
uploads to the service and authorized operators. Exclude file identifiers, names, manifest
bodies and full file URLs from logs. Each API deployment, including rollback, clears all
server-side transfers, even before their usual expiry. Do not retain transfer backups.
Tell users about the interruption before deployment. This does not erase downloaded copies.

## Review before release

Before enabling a feature, document new fields, hosting, access, retention, deletion, permission
prompts and any third-party processing in each affected product's privacy notice. Keep draft claims
out of live policies.

## Contact

Contact <support@snapcopy.cc> with privacy concerns.
