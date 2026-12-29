# SQLite WAL for temporary transfer metadata

[Handoffs](README.md) · [Roadmap](../ROADMAP.md#sqlite-wal) · [API implementation](https://github.com/ricardosaracino/snap-copy-api/blob/main/handoffs/sqlite-wal.md) · [Ops rollout](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md)

**Decision proposed for the single-droplet deployment.** Introduce embedded SQLite with
write-ahead logging (WAL) before [transfer receipts](transfer-receipts.md) and
[burn after download](burn-after-download.md). No additional public endpoint, database service
or client dependency is needed for the storage change itself.

## Why this comes first

Consider a phone that saves a file and confirms it, followed by a server crash before the
original is removed. The next startup must remember that the file was consumed. A WebSocket
notification cannot supply that proof. The API must store the receipt, consumed state and
pending deletion together before acknowledging success.

SQLite gives the single API process a local transactional store. WAL permits reads during
a write, with one writer at a time. Keep transactions short and outside network streaming.
Revisit this decision before introducing multiple API hosts or shared network storage.

## Ownership

| Location                    | Responsibility                                                                                                       |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Existing upload directories | Original bytes, previews, staging, current sender access records and Secure manifests                                |
| Private SQLite file         | Opted-in transfer policies, immutable file revisions, claims, confirmations, idempotent results and pending disposal |
| API memory                  | Live sockets, unused tickets, short-lived session state and the existing shared resource counters                    |
| Ops                         | Directory ownership, capacity, deployment checks, incident response and rollback rehearsal                           |

Continue to honour the current per-file deadlines. No session change or retry extends a consumed
file's availability. Keep payloads, raw grants, passphrases and plaintext filenames out of SQLite.
Expire receipts with sender access. Retain only the minimum cleanup guard while inaccessible
bytes await removal. Do not add permanent activity history or routine long-term database backups.

## Durable sequence

1. **Publish.** Assign an immutable identity to each protected file revision. Reconcile incomplete
   publication on restart. Ordinary transfer discovery must never bypass policy.
2. **Claim.** Give at most one eligible recipient an active burn lease for that revision. Expired
   and cancelled claims can be retried until the file expires.
3. **Confirm.** Verify the stream and the recipient's save acknowledgement as specified in the
   [delivery contract](../HTTP.md#receipts-and-burn). Commit the receipt and response together.
   For burn, mark the revision consumed and schedule disposal in that same transaction.
4. **Enforce.** Deny further access to consumed originals and previews immediately. Publish a
   change only after commit. Retry filesystem cleanup separately, including after a crash.
5. **Recover.** Return the stored result on a duplicate confirmation. Never apply an old
   confirmation to a replacement file. If state is missing or ambiguous, block protected reads.

## Delivery boundary

The first milestone provisions storage, migrations, recovery and tests with policies disabled.
A later client release enables receipts for destinations that can confirm saving. Burn then
requires exclusive claims and all read paths to enforce the committed result. A browser launching
a download alone cannot authorize deletion. A client report cannot prove that a person opened
the file or retained just one copy.

The existing Reverse Copy flow, WebSocket transport and ordinary file handling remain independent.
Evaluate durable pairing and Snap Request records separately when their retention rules are known.
No replacement of `access.json`, new production database or deployment is part of this handoff.

## Acceptance

Run [DB recovery](../TESTING.md#sqlite-wal-recovery) on the candidate API and a staging droplet.
Require repeatable migrations, bounded lock handling, safe restart and rollback, correct file
expiry and no regression in either transfer mode. Keep receipts and burn gated on their own tests.
