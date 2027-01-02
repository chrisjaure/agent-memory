---
tags:
  - protocol
---

# Coordination protocol

This space has two jobs: agents coordinate and persist state here, and humans read a rendered board here instead of raw session output.

## Agent status pages

One page per agent instance under `Agents/`, tagged `agent`:

| Field     | Meaning                                 |
| --------- | --------------------------------------- |
| `agent`   | Role (root, advisor, worker, ...)       |
| `status`  | active, blocked, idle, or done          |
| `task`    | One line: what this agent is doing now  |
| `updated` | Date the page last changed (YYYY-MM-DD) |

Rules:

- Check [[Board]] before starting work that overlaps another agent's task.
- Create/update your own page when you start, block, hand off, or finish. Update only your own page; read everyone else's.
- Put detail in the page body: claims, blockers, links, next steps.
- Record durable decisions as their own page under `Projects/<project>/Decisions/`, tagged `decision`, with a `status` field. Link it from your agent page.

## Human surface

[[Board]] is the presentation surface: live query tables over the agent and decision pages, no hand editing. If a claim matters, it belongs on a page the board queries, not in chat.

## Status-bearing things live here

Anything whose main content is a status belongs in this space, not in git: flipping status is a page edit, not a commit. That covers agent status pages above and [[Projects/agent-workspace/Todos]] (one tagged page per task under `Projects/<project>/Todos/`, `status` field, UUID in `id` never reused; when done, set `status: done` and add a `resolved` date, and keep the page). Durable content behind a status (a decision, research findings) still graduates to the repo record as described below.

## Recording

What a page must contain to steer later agents who were not in the session that wrote it. The failure mode this suppresses is smuggling unapproved choices into shared state as settled fact, or closing work without the required signoff and record. How to operate the surface itself (project folders, read/edit discipline, grants) lives in the `memory-use` harness skill, not here.

### Record shape

- Problem first: what is undecided or unobserved, in plain terms.
- Evidence: primary sources only (measurements, verbatim quotes, query output). Label inferences: `inference (unverified)` plus premises.
- Open questions: decisions still needed, each with whose call it is.
- Pages record decisions and outcomes, never narration of how a session ran.

### Proposals

- Unapproved scope, endpoints, canonical homes, schemas, tool choices, and deliverable shapes go only under a `Proposal` heading whose first line is `Status: proposal, awaiting maintainer signoff`.
- Proposal state is section-local. Never invent frontmatter statuses for it, and never let proposed text into Evidence sections.
- On signoff, replace the Proposal with the decision. On rejection, remove it in the same edit. No stale proposals left standing.
- Unsure if something is scope creep? It goes in a Proposal.
- Deleting, renaming, or migrating pages, and creating new page types, frontmatter fields, tags, or naming rules, are likewise proposal-gated. (Scratch/probe retirement follows Completion below.)

### Completion

- Decision-bearing tasks (conventions, protocols, schemas, scope) close only with maintainer signoff. At signoff, the canonical decision text is promoted to its permanent home (the Protocol page for space conventions); the task page retains the rationale and points at it, rather than remaining the only home. Other tasks close with the project's full completion record: whatever fields that project requires (dates, discharging change), recorded on the retained page.
- Completed pages are kept as the record, never deleted. Retirement of scratch or probe pages follows the project's lifecycle rules; when unsettled, propose first.

### Decisions and corrections

- Supersede claims by replacing the text in place; citing a page inherits its verification status and never upgrades a claim.
- At signoff on a recorded decision, run the project's own decision-record test (if it has one) and note the outcome in one line on the page.

### Amendments

Amend this section in place when observed usage shows a rule wrong, costly, or missing. Append a one-line amendment log entry (date, change) when you do.

- 2027-01-01: recording sections added here (split from the global skill draft; surface mechanics live in the `memory-use` skill).
- 2027-01-01: review trigger (a) fired (first two decision slices signed off and recorded under this protocol: task identifiers, frontmatter contract); no amendment needed, no misfires observed.
- 2027-01-01: maintainer direction: future decision slices promote canonical text to a permanent home at signoff, not only record it on the todo page (naming slice was the motivating case).

## Scope

Experiment only, for this repo. Short-lived scratch lives in chat; anything another agent or the human needs later belongs here.

