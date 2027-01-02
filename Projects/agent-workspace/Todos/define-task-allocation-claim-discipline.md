---
tags:
  - todo
status: open
opened: 2027-01-01
---

# Define task allocation claim discipline

## Problem

Task allocation is not defined beyond one sentence in [[Protocol]]: "`in-progress` is the claim state" (Page frontmatter). Who may claim, who flips status back when work stops, and whether a claim is a lock are unspecified, so concurrent root sessions cannot tell from the space alone whether a task is allocated, by whom, or stale. Related but distinct: [[Projects/agent-workspace/Todos/decide-adopting-threads-pattern]] (conversation pages and identities) and [[Projects/agent-workspace/Todos/scheduling-primitive]] (future scheduling of agents).

## Evidence

- Rendered [[Projects/agent-workspace/Todos]] on 2027-01-01: 9 open, 0 `in-progress`, 17 done (26 total), during active sessions. Most delegated work is bounded slices that do not map 1:1 to project task pages, so the claim state is currently unused.
- [[Protocol]] Page frontmatter defines the `todo` contract as `tags: [todo]`, `status: open | in-progress | done`, `opened`, `resolved` (required exactly when done), `parent`. No assignee, claim owner, or expiry field; "Other page types have no contract... Do not invent fields by analogy."
- [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]] (done) deferred claim ownership: "Who holds the claim (owner field, keying, expiry) is not defined here; it belongs to finalize-coordination-protocol." That task closed and [[Protocol]] was finalized, but the owner question remains silent in [[Protocol]].
- Root-session `AGENTS.md` says to check the Board before overlapping delegated work, but live Boards query `decision` pages only; tasks render on [[Projects/agent-workspace/Todos]]. The pointer therefore misses task claims.

## Open questions

- Maintainer: approve the claim discipline in the Proposal below, or define a different claim owner / fields? (Decision belongs to maintainer; see [[Protocol]] Completion.)
- Maintainer: does abandoning the claim need a timeout rule, or is manual reset by the claiming root / maintainer sufficient at current scale (single maintainer, few concurrent roots)?
- Maintainer: should the stale agent-status text in repo docs (`surfaces/silverbullet/README.md`, architecture Surfaces section, SilverBullet guide, seed script) be cleaned up in the same change, and does ADR-0023 need a superseding ADR? (Separate scope; only if maintainer wants it bundled.)

## Proposal

Replace the last sentence of the `todo` bullet in [[Protocol]] Page frontmatter, leaving fields and the status enum untouched:

> `in-progress` records an allocation claim made by a root session or the human maintainer, not an exclusive lock or liveness lease. Before delegating overlapping work, root checks the rendered project Todos page and reads the candidate task page directly, sets `status: in-progress`, and keeps workers collision-free through disjoint file scopes or worktrees. A worker edits only the todo page(s) named in its task prompt and never self-claims unassigned work; `done` requires the discharging change on the page and, for decision-bearing tasks, recorded maintainer signoff (Completion). The claiming root or human maintainer returns abandoned in-progress tasks to `open` after checking linked work evidence; pane or job exit never resets status automatically.

Companion repo edit, same change after signoff: point the root `AGENTS.md` coordination bullet at the rendered `Projects/<project>/Todos` page for task claims (Boards list decisions), keeping "note and proceed" when the server is down.

Explicit non-goals (do not build as part of this): assignee / claimed-by / claimed-at / priority / blocked fields or statuses, allocation tags, assignment or agent-status pages, heartbeat or lease expiry, autonomous worker self-claiming from open tasks. Each stays proposal-gated until a second instance and a query consumer exist (see [[Protocol]] Page tags).

On maintainer signoff: apply the [[Protocol]] replacement in place, append a one-line Amendments log entry, apply the `AGENTS.md` pointer fix, and close this task with signoff recorded here. On rejection: remove this Proposal section in the same edit.
