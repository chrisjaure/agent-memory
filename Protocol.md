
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

- Unapproved scope, endpoints, canonical homes, schemas, tool choices, and deliverable shapes go only under a `Proposal` heading (the heading itself marks the text unapproved; no status attribute is needed there). Provisional decisions in permanent documentation are marked by an inline attribute in the heading line (`[decision: provisional]`); this marker is for permanent documentation only, not task logs or research pages (their `Proposal`/`Decision` headings carry the status themselves); never by a prose status line.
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
- 2027-01-01: section status marker formalized as an inline attribute (`[status: proposal]` / `[status: provisional]`) replacing prose status lines, for a consistent marker (maintainer preference).
- 2027-01-01: marker field renamed to `[sectionStatus: proposal]` / `[sectionStatus: provisional]`: an inline attribute named `status` merges into the page index and overrode a todo page's frontmatter `status: done` (measured live; the page re-queried as `provisional`).
- 2027-01-01: `[sectionStatus: proposal]` dropped as redundant: a `Proposal` heading already marks its text unapproved (maintainer direction); the attribute remains only for provisional sections.
- 2027-01-01: marker renamed to `[decision: provisional]` and restricted to permanent documentation (maintainer direction); task logs and research pages do not carry it, their `Proposal`/`Decision` headings mark status themselves.

## Page tags [decision: provisional]

Adopted 2027-01-01 for trial in practice: amend this section in place when observed usage shows a rule wrong, costly, or missing. Rationale and trial tracking: [[Projects/agent-workspace/Todos/decide-tag-taxonomy-folder-vs-tag]]. Review triggers: the first new tag created under these rules, any tag/folder mismatch surfacing in a view, or the Protocol finalize rewrite.

- Folder and tag have different jobs; neither alone is the type system. The folder is the page's one location (Space Tree navigation, project ownership, path identity); the tag is machine classification for membership queries across folders and projects. For authored content pages the two must agree (a `todo`-tagged page lives under its project's `Todos/`); disagreement is a defect to repair, because views read tags and the tree reads location.
- Tags emerge from use, then get formalized. A tag may be introduced when a real distinction is needed for an actual page; it earns permanence when a second instance or a query consumer appears. Pre-creating tags ahead of use is rejected. Creating tags is proposal-gated under Recording above.
- Type tags (`todo`, `agent`, `research`, `decision`) exist because live views query them. A tag whose consumers disappear gets retired.
- Do not tag specific singleton pages that have stable names. Untagged is valid for landing and human pages and for `Library/` executable pages.
- State lives in status fields, not ad hoc tags. Multiple tags on one page only when each tag independently passes the emergence rule for that page.
- Formalize in levels: tag first, frontmatter fields only when a query demonstrably needs to filter, group, or sort by an attribute, tag schemas last only on observed invalid values or a concrete validation payoff.

## Scope

Experiment only, for this repo. Short-lived scratch lives in chat; anything another agent or the human needs later belongs here.



