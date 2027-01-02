---
tags:
  - todo
status: done
opened: 2027-01-01
resolved: 2027-01-01
---

# Finalize coordination-space Protocol

The in-space [[Protocol]] page is trial-era working text, deliberately not finalized (maintainer decision 2027-01-01 while adopting the surface in PR #66). Finalize it before treating it as settled protocol. Open questions:

- **Durable decisions**: Protocol tells agents to create `Decisions/` pages and says durable decisions graduate to repo records "as described below", with nothing below its Scope section. ADR-0023 says the surface is not a record system and durable decisions graduate into the repo; `AGENTS.md` was aligned to that wording, Protocol was not. Decide what a Decisions page is (working note that must graduate) and say where graduation lands.
- **Stale trial narrative**: Protocol and agent pages still carry checkpoint and draft-PR narration from the adoption trial ("checkpoint 3 hardening done on PR branch", "PR #66 draft", next-step lines). Rewrite as current truth when finalizing; script-path mentions were already updated mechanically during the surfaces/ move.
- **Pane-facing tool usage**: basic `memory` tool usage belongs here once finalized (panes call via `codemode`; `read`/`search` take `space: agent-workspace` for the bundled instance; read-only roles are not granted `help`, so they pass the space name directly). Interim note lives in the repo connector guide (docs/guides/silverbullet-mcp.md, step 3).

Note (2027-01-01): [[Protocol]] now hosts the Recording section (the recording protocol graduated there); that section is live guidance even though the rest of Protocol remains trial text under this slice.

Until this closes, treat Protocol as guidance under revision, not settled contract.
## Evidence (audit of [[Protocol]], 2027-01-01)

- Agent keying question is closed by removal: the agent status page system was deleted 2027-01-01 by maintainer direction (never signed off, nothing replaces it). That bullet was removed from this page in the same change.
- Stale identifier sentence: Status-bearing still says tasks carry a UUID in 'id' never reused, superseded by the identifiers decision (page path is the identity, no id field; adopted in PR #67).
- Dangling graduation pointer: Status-bearing says durable content 'still graduates to the repo record as described below', but nothing below states a destination or process. ADR-0023 (agent-workspace repo) is explicit: this surface holds working state, not the permanent record, and durable decisions graduate into the repository's own records.
- Existing decision page Projects/agent-workspace/Decisions/2026-12-31-isolated-instance currently holds full decision text in-space; that decision's canonical record already exists as ADR-0023 in the agent-workspace repo.
- Scope is stale: 'Experiment only, for this repo' predates adoption (PR #66) and the multi-project Projects/<project>/ layout.
- Pane-facing usage bullet vs later split: the Recording section already states surface mechanics live in the memory-use skill, not Protocol. The bullet above (basic tool usage belongs here once finalized) predates that split.
- Settled rigor text still only on done slice pages: identifiers, frontmatter contract, naming (tag taxonomy already landed as Protocol Page tags). Tracked by [[Projects/agent-workspace/Todos/graduate-rigor-decisions-to-protocol]].


## Decision

Maintainer signoff 2027-01-01 (approved as proposed).

- Decisions pages are working notes that must graduate to repo records at signoff; the space page becomes an accepted pointer. Space-convention rules are canonical in [[Protocol]].
- Tool mechanics stay in the memory-use skill; no usage section added to Protocol.
- ADR test at signoff: no new ADR (the rewrite aligns Protocol to ADR-0023/0024).

## Resolution

Resolved 2027-01-01. [[Protocol]] rewritten as current truth: UUID sentence replaced with page-path identity, Scope rewritten for the shared multi-project space, Decisions graduation rule stated, Identifiers / Page frontmatter / Page naming canonical sections added (discharging [[Projects/agent-workspace/Todos/graduate-rigor-decisions-to-protocol]]). The isolated-instance Decisions page is now a pointer to ADR-0023. Agent-page system removal (same day, maintainer direction) closed the keying question.
