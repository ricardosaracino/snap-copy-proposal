# Agent instructions for Snap Copy Proposal

## Start here

[README](README.md) · [Privacy policy](PRIVACY.md) · [License](LICENSE) · [Handoffs](handoffs/README.md) · [Changelog](CHANGES.md)

Run `git status --short` and review the relevant diff before editing. Preserve unrelated changes.

| Task              | Where to start                                                                                                                                                                                        |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Project ownership | Read the [suite handoff](handoffs/project-suite.md) and [feature index](handoffs/README.md). Identify the affected clients and check implementation status before revising the [roadmap](ROADMAP.md). |
| Contracts         | Compare [HTTP](HTTP.md), [WebSockets](WEBSOCKETS.md), [operations](OPERATIONS.md) and [privacy](PRIVACY.md). Keep the current behaviour and proposed changes clearly labelled.                        |
| Verification      | Map each decision to a [test case](TESTING.md) and an owning project. Check links, example payloads and any deployment implications.                                                                  |

## Current contract and clean deployments

- No backward compatibility and no migrations. Keep one current API, event protocol, client
  format and complete database schema. Remove superseded code, adapters and examples.
  Update tests and affected documentation in the same change. Never negotiate a legacy format.
- Coordinate breaking changes across the suite. Every API deployment or rollback starts
  with empty transfer storage and the target schema. Follow the
  [Ops reset procedure](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md).
  Ordinary restarts reuse the current store. Never reset on startup or erase users’ saved copies.
- In Snap Copy Web, use Angular `@defer` only for the header's popup menus. Keep the
  triggers available immediately and open the requested menu on the first click or keypress.
  Render dialogs, key prompts and transfer views directly. Never use RxJS `defer()`.
  Cover cancellation, cleanup and retries in tests.

## Git permissions

- Leave edits unstaged for review by default. A request to commit authorizes staging and committing the requested work. A request to push also authorizes the necessary commit and a normal push to the requested branch, including `main` when specified.
- Apply permission only to the repositories and changes in the current request. For a multi-project request, check each repository separately. Preserve unrelated staged, unstaged and untracked work.
- Review the diff, run applicable checks and verify the destination before pushing. If the remote advances, inspect the new commits and revalidate the combined result. Verify the remote commit and report any failed or skipped checks.
- Get separate explicit authorization for history rewrites, force pushes, tags, releases, signing, store submissions and deployments. A Git push alone grants none of these permissions.

## Handoff lifecycle

Use the [handoff index](handoffs/README.md) as the source of status. Read the relevant brief and check the current branch before resuming work. Keep one row per brief and update it in the same change as the work.

- **Planned** records a proposal. **In progress** means work has started. **Blocked** names the dependency and what would unblock it.
- **Partial** separates working behaviour from outstanding scope. **Implemented** requires a link to the implementation or delivered document and verification evidence. Record release status separately.
- **Archived** retains the history of a retired or superseded item. Link its replacement or explain why it ended. Reopen the existing item if work resumes.

For a new brief, use `handoffs/<topic>.md`. Record the goal, owning component, current behaviour, remaining work, relevant files, checks and results, and the next concrete action. Keep secrets and personal data out of examples. Use the existing guide directly when it already covers the topic.

## Project scope

This is the planning repository. Keep implementation code, production settings, store submissions
and user data in their owning projects. Check current repository sources before describing shipped
behaviour. An approved plan and a released capability are distinct states. Change another repository
only when the user includes it in the task.

## Transfer storage policy

- Never plan or implement a transfer data migration. Maintain one complete schema for the
  current API build. Do not add upgrade scripts, imports, backfills, dual reads or adapters.
- Every API deployment, including a redeploy or rollback, starts empty. Stop the API, clear
  both private upload roots and the dedicated SQLite directory, then use the target build's
  installer to create the schema and identity. Discard old links, access and manifests.
  Never back up or restore transfer data as part of deployment.
- Keep the reset out of service startup, crash recovery, reboots and web-only or configuration-only
  changes. Ordinary starts must verify the existing store and fail closed on a mismatch.
- Use file UUIDs exclusively. Keep the stored filename separate for display and Secure decryption.
  Keep the [suite handoff](handoffs/project-suite.md), [test plan](TESTING.md#sqlite-wal-recovery)
  and [Ops runbook](https://github.com/ricardosaracino/snap-copy-ops/blob/main/handoffs/sqlite-wal.md)
  consistent with this policy.

## Maintaining decisions

- Give each feature its own `handoffs/<feature>.md`. Update [the index](handoffs/README.md),
  [roadmap](ROADMAP.md) and affected client links. Keep decisions in one place and link to them.
- Treat [HTTP](HTTP.md) and [WebSockets](WEBSOCKETS.md) as proposed shared contracts. For a
  change, record permission, lifetime, compatibility, failure, retry, cleanup and rollback behaviour.
- Use the product's existing names. Specify a single validation rule per concept and reuse shared
  actions, queue behaviour, error handling and status text. Keep identical controls consistent
  in typography, sizes, spacing, radius, colours, focus and disabled states.
- Use synthetic examples. Keep live identifiers, secrets, absolute workstation paths and recipient
  information out of examples. Keep privacy and security reporting instructions current.
- Identify the implementation owner, prerequisites and test evidence for every milestone. Never mark
  a feature complete based on this repository alone.

## Documentation and handoff

- Keep the README introduction and navigation above the detailed sections. Preserve section anchors, examples and third-party notices.
- Check relative links, heading targets and the final diff. Keep policy wording and licensing terms intact during layout changes.
- Summarize the change, checks run, remaining risks and next step if work is unfinished. Name the owner and next acceptance check for each unresolved decision.

## Verification and delivery

Check every local link and heading target, read the rendered tables, validate JSON examples and run
`git diff --check`. Update `CHANGES.md` for document changes. Review pending files and summarize
checks and remaining decisions.
For uncommitted work, suggest one concise imperative commit title and bullets. Never tag, deploy or publish a release
without an explicit request.
