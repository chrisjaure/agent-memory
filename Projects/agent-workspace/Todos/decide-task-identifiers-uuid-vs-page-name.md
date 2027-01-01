---
tags:
  - todo
title: "Decide task identifiers: UUID vs page name"
status: open
opened: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Decide task identifiers: UUID vs page name

Depends on both research slices: [[Projects/agent-workspace/Todos/research-silverbullet-mechanisms-for-rigor]] and [[Projects/agent-workspace/Todos/research-upstream-prior-art-for-rigor]].

Current state: 11 of 14 task pages carry a UUID `id`; the 3 pre-UUID seeded tasks have none, so the field is already optional in practice. Nothing queries by `id` today (the [[Projects/agent-workspace/Todos]] tables and [[Library/TodoChart]] select name/title/status/dates), yet citations still use UUIDs: the research probe page references its task as `todo: e8c53b30-...` in frontmatter, [[Projects/agent-workspace/Todos/scheduling-primitive]] mentions `66a9f309-...` in prose, and repo documents cite short UUIDs (e.g. `996319e6` in five agent definitions; `e8c53b30` in `docs/personas.md`, `docs/malleability-slope.md`, `docs/architecture.md`). Repo-side citations cannot use wikilinks, and `docs/architecture.md` records that UUID citations resolve only while this server is up. Upstream prior art (Threads) identifies pages by dated slug name, with no UUIDs.

Decide:

- Drop `id` entirely: in-space references are wikilinks (`[[Projects/agent-workspace/Todos/agent-effort-control]]`), repo references cite the page path as text. Requires verifying what a page rename does to wikilinks in this space (see the mechanisms research slice).
- Keep `id` only as an external citation key for repo documents, with a rule that in-space references always use wikilinks (replace the UUID-valued frontmatter/prose references above).
- Keep both with distinct jobs, and state the jobs explicitly.

Out of scope here: executing any repo citation sweep (a follow-on slice created only after this decision), and page naming rules ([[Projects/agent-workspace/Todos/define-page-naming-conventions]]).

## Evidence

Recorded 2027-01-01.

- Nothing queries by `id`: the [[Projects/agent-workspace/Todos]] tables and [[Library/TodoChart]] select name/title/status/dates. The field is already optional in practice (3 of 14 task pages have none).
- Repo-side UUID citations verified 2027-01-01 by repository search: `996319e6` appears once in each of five agent definitions (`agents/{architect,comment-sicko,researcher,reviewer,worker}/AGENT.md`); `e8c53b30` is cited in `docs/personas.md` and `docs/malleability-slope.md`; `7ab78e6b` in `docs/personas.md`. These resolve only while this server is up, and are opaque to a reader without the space open (recorded in `docs/architecture.md`).
- Rename behavior (probe slice, 2027-01-01): no mechanism (MCP edit/write, space Lua, filesystem move) rewrites wikilinks on rename; moves are copy + link-rewrite + delete. Renaming/migrating pages is now proposal-gated ([[Protocol]], Proposals), so renames are deliberate events, not casual ones.
- Upstream prior art: Threads identify pages by dated slug name, no UUIDs ([[Projects/agent-workspace/Todos/decide-adopting-threads-pattern]]).
- Uniqueness without UUIDs: the full page path `Projects/<project>/Todos/<slug>` is unique across projects in the shared space; the slug alone is not.

## Proposal: drop `id`; page path is the identifier

Status: awaiting maintainer signoff (2027-01-01).

- No `id` field on new task pages. Existing `id` fields are removed when a page is next touched for other reasons; no big-bang sweep.
- In-space references are wikilinks using the full page path.
- Repo references cite the page path as plain text naming the space, e.g. `Projects/agent-workspace/Todos/memory-rigor` in space `agent-workspace`. Replacing the existing UUID citations in repo documents and agent definitions is a follow-on slice, created only after signoff.
- Rationale: `id` has no query job today; the page path is self-describing outside the space, where a UUID is opaque and server-dependent; rename risk is controlled by the proposal gate plus the copy-rewrite-delete migration practice.
- Cost accepted: a rename silently breaks plain-text repo citations (no dangling-link detection outside the space). Mitigation is the proposal gate and a repository-wide search at rename time, as already practiced during the 2027-01-01 migration.