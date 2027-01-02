# Changelog

## Unreleased

- Apply the menu-only Angular deferral rule and align the current contract checks with the rest of the suite.

### Added

- Document [sender recovery](handoffs/sender-recovery.md), per-file receipts and burn after a confirmed save.
- Add a [project suite handoff](handoffs/project-suite.md) covering all seven repositories and cross-client release checks.
- Record the clean deployment policy in [AGENTS.md](AGENTS.md) and the roadmap. Every API deployment discards uploads and recreates SQLite. Restarts reuse the existing database.
- Align the [UUID-only file contract](HTTP.md#file-uuids) with the API and update the staging checks.
- Document [SQLite WAL](handoffs/sqlite-wal.md) storage for access records, [file UUIDs](handoffs/sqlite-wal.md#file-uuids), filenames, expiry and Secure manifests.
- Document the proposed Snap Copy roadmap, shared contracts, privacy boundaries and feature handoffs.

### Technical Changes

- Specify the shared [receipt checks](HTTP.md#receipts-and-burn) and test contradictory sender snapshots in both sharing modes.
- Align the suite guide, HTTP examples and event protocol with schema 4, rotating sender access, required download claims and both directions of Reverse Copy.
- Clarify Git permissions and track each handoff in the [status index](handoffs/README.md).
- Align README navigation and privacy formatting. Add [agent instructions](AGENTS.md#start-here) for contract review and cross-project handoffs.
