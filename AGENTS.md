# Agent instructions for Snap Copy Proposal

## Scope

This is the planning repository. Keep implementation code, production settings, store submissions
and user data in their owning projects. Check current repository sources before describing shipped
behaviour. An approved plan and a released capability are distinct states. Change another repository
only when the user includes it in the task.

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

## Verification and delivery

Check every local link and heading target, read the rendered tables, validate JSON examples and run
`git diff --check`. Update `CHANGES.md` for document changes. Review pending files and summarize
checks and remaining decisions. Leave changes uncommitted unless explicitly asked to update Git.
Suggest one concise imperative commit title and bullets. Never tag, deploy or publish a release
without an explicit request.
