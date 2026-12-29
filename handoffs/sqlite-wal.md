# SQLite WAL for existing transfers

[Handoffs](README.md) · [Roadmap](../ROADMAP.md#sqlite-wal) · [API migration](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sqlite-wal.md) · [Manifest handoff](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/secure-manifest.md) · [Ops rollout](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md)

**Decision for Standard, Secure and Reverse Copy** — consolidate access, file deadlines and
Secure manifests in a single local SQLite database with write-ahead logging. Keep existing
links, write tokens, client encryption, limits, HTTP responses and WebSocket behaviour intact.
This is a storage plan. The deployed API still uses filesystem metadata.

The [eight-phase roadmap](../ROADMAP.md#sqlite-wal) covers the API and Ops work.
The Web, Android and Windows clients continue using their current contracts.
See the [API schema](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sqlite-wal.md#database-schema)
for the column definitions, constraints and indexes.

## Where the data lives

| Today                                               | After migration                                          | Behaviour to preserve                                                                                         |
| --------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Transfer folder and `access.json`                   | `transfers` row unique by mode and UUID                  | Validate the existing token digest, preserve the access deadline and retain the optional Reverse Copy marker. |
| `manifest.json` in a Secure folder                  | One nullable `transfers.manifest_json` field             | The client creates and unlocks the manifest. The API validates, stores and returns the complete object.       |
| Original modification time and measured file sizes  | `files` rows linked to the transfer, with indexed expiry | Each upload has its own publication time, fixed deadline, size and preview accounting.                        |
| Original, preview and staging bytes                 | Existing Standard and Secure storage roots               | Preserve file contents, path checks and encryption.                                                           |
| Active receive sessions, unused tickets and sockets | API memory                                               | A restart ends writes for existing receive sessions. Published files retain their read deadlines.             |

One API process owns the database on local storage. Keep transactions short. Reconcile disk
operations with committed metadata on startup. Track SQLite and WAL disk usage separately
from the application's existing transfer limits.

## Secure manifest

The UI sends the full v2 JSON to `PUT /secure/manifest/:uuid`. Store the validated, compact
object in one field on the same row as transfer access. A Secure transfer may contain files
before this field is populated. Standard transfers always leave it null. The API has no need
to query the encryption fields individually or decrypt the file.

`GET /secure/manifest/:uuid` still returns the same JSON object. One accepted publication
uses the reserved space once. An identical retry succeeds without another charge and a
different valid manifest cannot replace it. File replacement and individual file expiry leave
the manifest intact. It is removed with the transfer. Follow the
[API manifest handoff](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/secure-manifest.md) for validation, retries,
failure handling and the client compatibility checks.

## Two independent deadlines

For example, with 60-minute retention, a file published at 10:00 expires at 11:00. A second
upload at 10:20 can renew transfer access until 11:20. The first file still expires at 11:00.
Use the earlier of the access and file deadlines when authorizing a new read. A sender renewal
does not change existing file deadlines or extend the separate Reverse Copy write window.

Use the indexed deadlines to select due records for the existing minute sweep. Block expired
reads immediately. Remove originals and previews under the transfer lock and retain failed
deletions for retry. Recheck file identity so cleanup cannot remove a same-name replacement.

## Migration and release checks

Import existing records offline with their original deadlines, access digests, pending or
published manifests and capacity charges. Verify the imported data before retiring both JSON
files. After cutover use SQLite as the only authority for metadata. Stop on missing or corrupt
state. Never re-enable access using an old sidecar or a filesystem scan.

Require the [DB recovery exercise](../TESTING.md#sqlite-wal-recovery) on staging and a
coordinated rollback rehearsal. No client update, new HTTP operation or separate database
service is part of this change.
