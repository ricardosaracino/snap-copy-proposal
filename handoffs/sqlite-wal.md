# SQLite WAL for existing transfers

[Handoffs](README.md) · [Roadmap](../ROADMAP.md#sqlite-wal) · [API migration](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sqlite-wal.md) · [Manifest handoff](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/secure-manifest.md) · [Ops rollout](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md)

**Decision for Standard, Secure and Reverse Copy** — store transfer access, deadlines, file
metadata and Secure manifests in one SQLite database with write-ahead logging. Replace `slug`
with the file's existing `uuid`. Keep the transfer UUID and public sharing link unchanged.

The [eight-phase roadmap](../ROADMAP.md#sqlite-wal) covers the API, Ops and the
[client transition](../HTTP.md#client-transition). The current service still uses v2.
See the [API schema](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sqlite-wal.md#database-schema)
for the column definitions, constraints and indexes.

## Where the data lives

| Today                                               | After migration                                          | Behaviour to preserve                                                                                         |
| --------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Transfer folder and `access.json`                   | `transfers` row unique by mode and UUID                  | Validate the existing token digest, preserve the access deadline and retain the optional Reverse Copy marker. |
| `manifest.json` in a Secure folder                  | One nullable `transfers.manifest_json` field             | The client creates and unlocks the manifest. The API validates, stores and returns the complete object.       |
| Name-derived file identifier                        | Unique `files.uuid` and separate `files.filename`        | Standard retains the original name. Secure retains only the encrypted name.                                   |
| Original modification time and measured file sizes  | `files` rows linked to the transfer, with indexed expiry | Each upload has its own publication time, fixed deadline, size and preview accounting.                        |
| Original, preview and staging bytes                 | Existing Standard and Secure storage roots               | Preserve file contents, path checks and encryption.                                                           |
| Active receive sessions, unused tickets and sockets | API memory                                               | A restart ends writes for existing receive sessions. Published files retain their read deadlines.             |

One API process owns the database on local storage. Keep transactions short. Reconcile disk
operations with committed metadata on startup. Track SQLite and WAL disk usage separately
from the application's existing transfer limits.

## File UUIDs

A transfer UUID identifies the group. A file UUID identifies one published file within it.
Use the same file UUID for the original, previews, upload response, listing and deletion.
Keep `files.id` as the internal SQLite key. No additional random identifier is needed.

| Field               | Role                                                                                     |
| ------------------- | ---------------------------------------------------------------------------------------- |
| `files.transfer_id` | References the internal transfer row. Resolve the transfer by mode and UUID.             |
| `files.uuid`        | Globally unique public UUID v4. Use it for the storage basename and preview directory.   |
| `files.filename`    | Exact original Standard name or encrypted Secure name. Use safe display names in the UI. |

Enforce `UNIQUE (transfer_id, filename)`. Two transfers can each contain `report.pdf`.
Publishing the same stored name again in one transfer replaces that file. Give the replacement
a fresh UUID and deadline. An old UUID can no longer download or delete the replacement.
In Secure Copy, compare the encrypted names exactly. The server cannot compare decrypted names.

Clients use the [UUID file contract](../HTTP.md#file-uuids) for requests and keep the
encrypted `filename` for local decryption. The API continues to enforce mode, transfer,
authorization and expiry. See the [API handoff](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sqlite-wal.md#file-uuids).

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

Import existing access, deadlines, manifests and capacity charges offline. Preserve assigned
file UUIDs. Allocate one UUID for each file that lacks one. Record the mapping before moving
originals and previews. Verify counts, contents, paths and existing links before retiring the
old layout. Resume interrupted work from the recorded mapping. Never reconstruct access from
stale metadata or a directory scan.

Require the [DB recovery exercise](../TESTING.md#sqlite-wal-recovery) on staging and a
coordinated rollback rehearsal. Update Web, Android and Windows before retiring support for
the old file contract. No additional database service is required.
