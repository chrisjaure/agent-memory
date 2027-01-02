---
tags:
  - todo
status: done
opened: 2027-01-01
resolved: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Decide task identifiers: UUID vs page name

Depends on both research slices: [[Projects/agent-workspace/Todos/research-silverbullet-mechanisms-for-rigor]] and [[Projects/agent-workspace/Todos/research-upstream-prior-art-for-rigor]].

Current state: 11 of 14 task pages carry a UUID `id`; the 3 pre-UUID seeded tasks have none, so the field is already optional in practice. Nothing queries by `id` today (the [[Projects/agent-workspace/Todos]] tables and [[Library/Todo Chart]] select name/title/status/dates), yet citations still use UUIDs: the research probe page references its task as `todo: e8c53b30-...` in frontmatter, [[Projects/agent-workspace/Todos/scheduling-primitive]] mentions `66a9f309-...` in prose, and repo documents cite short UUIDs (e.g. [[Projects/agent-workspace/Todos/agent-effort-control]] in five agent definitions; [[Projects/agent-workspace/Todos/adopt-knowledge-surface]] in `docs/personas.md`, `docs/malleability-slope.md`, `docs/architecture.md`). Repo-side citations cannot use wikilinks, and `docs/architecture.md` records that UUID citations resolve only while this server is up. Upstream prior art (Threads) identifies pages by dated slug name, with no UUIDs.

Decide:

- Drop `id` entirely: in-space references are wikilinks (`[[Projects/agent-workspace/Todos/agent-effort-control]]`), repo references cite the page path as text. Requires verifying what a page rename does to wikilinks in this space (see the mechanisms research slice).
- Keep `id` only as an external citation key for repo documents, with a rule that in-space references always use wikilinks (replace the UUID-valued frontmatter/prose references above).
- Keep both with distinct jobs, and state the jobs explicitly.

Out of scope here: executing any repo citation sweep (a follow-on slice created only after this decision), and page naming rules ([[Projects/agent-workspace/Todos/define-page-naming-conventions]]).

## Evidence

Recorded 2027-01-01.

- Nothing queries by `id`: the [[Projects/agent-workspace/Todos]] tables and [[Library/Todo Chart]] select name/title/status/dates. The field is already optional in practice (3 of 14 task pages have none).
- Repo-side UUID citations verified 2027-01-01 by repository search: [[Projects/agent-workspace/Todos/agent-effort-control]] appears once in each of five agent definitions (`agents/{architect,comment-sicko,researcher,reviewer,worker}/AGENT.md`); [[Projects/agent-workspace/Todos/adopt-knowledge-surface]] is cited in `docs/personas.md` and `docs/malleability-slope.md`; [[Projects/agent-workspace/Todos/teach-in-layers]] in `docs/personas.md`. These resolve only while this server is up, and are opaque to a reader without the space open (recorded in `docs/architecture.md`).
- Rename behavior (probe slice, 2027-01-01): no mechanism (MCP edit/write, space Lua, filesystem move) rewrites wikilinks on rename; moves are copy + link-rewrite + delete. Renaming/migrating pages is now proposal-gated ([[Protocol]], Proposals), so renames are deliberate events, not casual ones.
- Upstream prior art: Threads identify pages by dated slug name, no UUIDs ([[Projects/agent-workspace/Todos/decide-adopting-threads-pattern]]).
- Uniqueness without UUIDs: the full page path `Projects/<project>/Todos/<slug>` is unique across projects in the shared space; the slug alone is not.

## Decision: drop `id`; page path is the identifier
Canonical text: [[Protocol]] (Identifiers section).


Signed off by maintainer 2027-01-01. ADR test at signoff: no ADR (deferred until observed usage; maintainer decision recorded on [[Projects/agent-workspace/Todos/graduate-recording-protocol-to-repo-record]]). Adoption executed 2027-01-01: space `id` strip done; repo citations in [PR #67](https://github.com/chrisjaure/agent-workspace/pull/67).

- No `id` field on new task pages.
- In-space references are wikilinks using the full page path.
- Repo references cite the page path as plain text naming the space, e.g. `Projects/agent-workspace/Todos/memory-rigor` in space `agent-workspace`.
- **One-time sweep at adoption (not at-next-touch).** Keeping `id` around on untouched pages is expensive and confusing: every reader must guess whether a lingering UUID is load-bearing. At adoption, in a single change: strip `id` from the 11 pages that carry it; convert in-space UUID references (research `todo:` frontmatter, prose mentions such as [[Projects/agent-workspace/Todos/explore-gh-aw-workflows]] in scheduling-primitive) to wikilinks; replace repo citations in living files (verified 2027-01-01: five `agents/*/AGENT.md` citing [[Projects/agent-workspace/Todos/agent-effort-control]], `docs/architecture.md`, `docs/personas.md`, `docs/malleability-slope.md`, `scripts/pi-session-provenance`, `docs/research/README.md`) with page paths. Mapping for the sweep: [[Projects/agent-workspace/Todos/agent-effort-control]] = agent-effort-control, [[Projects/agent-workspace/Todos/adopt-knowledge-surface]] = adopt-knowledge-surface, [[Projects/agent-workspace/Todos/teach-in-layers]] = teach-in-layers, [[Projects/agent-workspace/Todos/explore-gh-aw-workflows]] = explore-gh-aw-workflows, [[Projects/agent-workspace/Todos/better-permission-system]] = better-permission-system, [[Projects/agent-workspace/Todos/finalize-coordination-protocol]] = finalize-coordination-protocol, [[Projects/agent-workspace/Todos/adaptive-pr-review-triage]] = adaptive-pr-review-triage, [[Projects/agent-workspace/Todos/agent-primitive]] = agent-primitive, [[Projects/agent-workspace/Todos/test-refactor]] = test-refactor, [[Projects/agent-workspace/Todos/scheduling-primitive]] = scheduling-primitive, [[Projects/agent-workspace/Todos/improve-test-runner]] = improve-test-runner.
- The sweep includes accepted ADRs (ADR-0003 citing [[Projects/agent-workspace/Todos/better-permission-system]], ADR-0006 citing [[Projects/agent-workspace/Todos/agent-effort-control]]) and dated research snapshots: link-only replacements of UUID citations with page paths, no finding or decision text changed. Maintainer granted PR permission for the ADR updates on 2027-01-01. `docs/architecture.md` line 70 (the server-down resolution caveat) is deleted in the sweep, since no citation depends on UUID resolution anymore.
- Rationale: `id` has no query job today; the page path is self-describing outside the space, where a UUID is opaque and server-dependent; rename risk is controlled by the proposal gate plus the copy-rewrite-delete migration practice.
- Cost accepted: a rename silently breaks plain-text repo citations (no dangling-link detection outside the space). Mitigation is the proposal gate and a repository-wide search at rename time, as already practiced during the 2027-01-01 migration.

## Resolution

Resolved 2027-01-01. Discharging change: [PR #67](https://github.com/chrisjaure/agent-workspace/pull/67) merged (agent-workspace), carrying the repo citation replacements. Space-side adoption executed the same day: `id` stripped from all task pages, in-space UUID references converted to wikilinks, research `todo:` reference converted to a `task:` wikilink.



