---
tags:
  - todo
status: in-progress
opened: 2027-01-01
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

## Proposal

Presenter: root session, 2027-01-01. Awaiting maintainer signoff on the two decisions; the rewrite mechanics follow from them.

1. **Decisions pages are working notes that must graduate.** A Projects/<project>/Decisions/ page holds a decision while it is being made; at signoff the canonical text graduates to a repo record (an ADR when the repo ADR test in CONTRIBUTING.md fires, otherwise the relevant living doc) and the space page becomes a short pointer (status: accepted, link to the repo record, one-line outcome), retained and still Board-queryable. Space-convention rules are the exception already established: their canonical home is [[Protocol]] (Recording, Page tags precedents). At execution, the isolated-instance page becomes such a pointer to ADR-0023.
2. **Tool mechanics stay in the skill.** No usage section is added to [[Protocol]]; the Recording statement (mechanics live in the memory-use skill) stands, and the pane-facing bullet above is treated as superseded by that split. Maintainer may override.
3. **Protocol rewrite as current truth:** replace the UUID sentence with page-path identity; rewrite Scope (shared multi-project space, adopted surface, chat for short-lived exchange vs here for anything needed later); replace the dangling graduation sentence with rule 1; fix the intro job sentence to task/decision state rather than agent coordination.
4. **Graduate settled rigor text in the same rewrite:** add condensed canonical sections to [[Protocol]] for identifiers, the per-type frontmatter contract, and page naming, sourced from the settled slice decisions; each slice page gains a pointer to its Protocol section. Tag taxonomy needs nothing (already Page tags). This discharges [[Projects/agent-workspace/Todos/graduate-rigor-decisions-to-protocol]].
5. **Closeout:** this page gets a Resolution naming the rewrite; [[Protocol]] loses its trial-era framing where the rewrite touches it. The deferred skill-to-Protocol pointer recorded on [[Projects/agent-workspace/Todos/graduate-recording-protocol-to-repo-record]] is already satisfied by the Recording section naming the skill, so nothing extra is owed there.
