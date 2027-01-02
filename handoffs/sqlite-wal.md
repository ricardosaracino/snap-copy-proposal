# SQLite WAL for existing transfers

[Handoffs](README.md) · [Roadmap](../ROADMAP.md#sqlite-wal) · [API storage](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sqlite-wal.md) · [Manifest handoff](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/secure-manifest.md) · [Ops rollout](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md)

**Decision for Standard, Secure and Reverse Copy** — store transfer access, deadlines, file
metadata and Secure manifests in one SQLite database with write-ahead logging. A transfer
UUID identifies a share. A file UUID identifies one published file.

**No migrations.** All API deployments, including redeploys and rollbacks, end active shares
and start empty. Ordinary service restarts preserve unexpired shares.

The [eight-phase roadmap](../ROADMAP.md#sqlite-wal) covers the API, Ops and the
[client transition](../HTTP.md#client-transition). API v2 currently installs schema 4.
See the [API schema](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sqlite-wal.md#database-schema)
for the column definitions, constraints and indexes.

## Where the data lives

| Data                                                | Location                                         | Behaviour                                                                                             |
| --------------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| Installation identity                               | Singleton row and matching private identity file | Verify at startup. Generate a fresh pair on deployment.                                               |
| Transfer access                                     | `transfers` row unique by mode and UUID          | Store access digests, deadlines and either delivery grants (digests) or a Reverse Copy marker.                                   |
| Download claims | `delivery_claims` | Each claim records its digest, file UUID and stream stage. |
| Confirmations | `receipts` | Keep one confirmed file UUID, timestamp, burn result and claim digest per file. |
| Secure manifest                                     | Nullable `transfers.manifest_json`               | The client creates and unlocks the manifest. The API validates and returns the complete object.       |
| File metadata                                       | `files` rows linked to the transfer              | Keep the file UUID, exact stored name, original and preview sizes, publication time and fixed expiry. |
| Original, preview and staging bytes                 | Separate Standard and Secure roots               | Use private storage outside the public site.                                                          |
| Active receive sessions, unused tickets and sockets | API memory                                       | A restart ends receive writes. Published files keep their deadlines.                                  |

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
failure handling and the coordinated client checks.

## Two independent deadlines

For example, with 60-minute retention, a file published at 10:00 expires at 11:00. A second
upload at 10:20 can renew transfer access until 11:20. The first file still expires at 11:00.
Use the earlier of the access and file deadlines when authorizing a new read. A sender renewal
does not change existing file deadlines or extend the separate Reverse Copy write window.

Use the indexed deadlines to select due records for the existing minute sweep. Block expired
reads immediately. Remove originals and previews under the transfer lock and retain failed
deletions for retry. Recheck file identity so cleanup cannot remove a same-name replacement.

## Deployment and release checks

1. Close traffic, stop the API and stage the target build. Notify users that existing links
   will stop working. Keep only code and configuration for rollback.
2. Clear the contents of both private upload roots, including previews and staging files.
   Reset the dedicated database directory, including the identity and SQLite sidecars.
3. Run the build's installer once as the service account. It creates all tables and indexes
   from the current schema. Start one API process. Verify WAL, the expected schema and both
   sharing modes before opening traffic. Test that previous links no longer work.
4. A rollback repeats the same sequence using the previous verified build. Never restore
   transfer data. Ordinary restarts verify the existing database and must fail safely if it
   is missing or incompatible. Never attach the reset to service startup.

Run the [staging exercise](../TESTING.md#sqlite-wal-recovery) and the
[Ops checks](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md#file-uuid-checks).
