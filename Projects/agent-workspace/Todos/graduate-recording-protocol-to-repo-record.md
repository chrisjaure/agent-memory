---
tags:
  - todo
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
status: in-progress
opened: 2027-01-01
description: Recording protocol text now lives in the Protocol Recording section and surface mechanics in the memory-use skill; ADR review deferred until observed usage, re-run the ADR test then.
---

# Graduate recording protocol to repo record

## What needs your decision (plain version)

Only these three things need you. Everything else (writing the text, the [[Protocol]] pointer, closing the old slice) is mechanical and root handles it.

1. **Where the protocol text lives in the repo.** Options: (A) a new guide, `docs/guides/recording-protocol.md`; (B) a section inside the existing SilverBullet guide, `docs/guides/silverbullet-mcp.md`; (C) the surface README, `surfaces/silverbullet/README.md`. Root recommendation: **A**. The protocol is about writing memory pages generally, not about MCP mechanics, and a standalone guide is what future sessions will be pointed at.
2. **Formal decision record (ADR) now, or later?** An ADR freezes the decision as settled history. We have adopted the protocol but not yet used it on a real task, so root's recommendation is: **later**, after the identifiers and frontmatter decisions have been recorded under it once. Graduating the guide text now does not freeze anything; the guide stays editable.
3. **When.** Now, or after those first two tasks use the protocol informally? Root recommendation: **guide now** (so future sessions can find and follow it), ADR later per item 2.

Reply with picks (or accept the recommendations) and graduation proceeds.
**Decision record:** 2027-01-01 maintainer: ADR later; timing now; home is not a guide (guides are for humans customizing the workspace). Agent procedures belong in `AGENTS.md`, or `pi/AGENTS.md` if global. Destination needs more thought. Update 2027-01-01: global skill only (`pi/skills/`); all project agents inherit `memory` MCP access (maintainer-confirmed), so the space gets project-specific root folders; existing pages move under the agent-workspace project folder while migration is cheap; boards both per-project and cross-project. Current `Agents/` protocol is not maintainer-approved (see [[Projects/agent-workspace/Todos/finalize-coordination-protocol]]).

**Problem:** [[Projects/agent-workspace/Todos/define-recording-protocol-for-memory-pages]] is adopted provisional and governs recording in principle, but nothing mechanically consumes it: [[Protocol]] does not mention it, no query or lint reads its section marking, and a fresh session following Protocol and the Board would never encounter it. Adoption without a discovery path produces no observed usage to adapt from.

**Evidence**

- Space search for "recording protocol" (2027-01-01, this session): inbound references only from [[Projects/agent-workspace/Todos/memory-rigor]] and [[Projects/agent-workspace/Todos/research-upstream-prior-art-for-rigor]]; [[Protocol]] contains no reference.
- [[Projects/agent-workspace/Todos/define-recording-protocol-for-memory-pages]] section 7 adaptation clause: slice stays open as the protocol's home while provisional and closes only when the text graduates (repo record canonical, pointer from [[Protocol]]).
- [[Projects/agent-workspace/Todos/finalize-coordination-protocol]] owns Protocol finalization and the general durable-decisions graduation destination; it does not carry this protocol's text or this move.

**Open questions**

- Destination: which living repo guide hosts the operational text, and does graduation now include an ADR (repo test re-run against current text per section 6/7 of the protocol page), or guide-only with the ADR deferred until observed usage exists?
- Timing tension to resolve explicitly: section 7 review trigger (a) (first decision slices recorded under the protocol) has not happened yet. Graduating to a living guide does not freeze the text (guides stay revisable, as does the amendment log), but an ADR does record a settled decision; maintainer to pick.
- Mechanics: pointer wording in [[Protocol]], amendment-log migration (log becomes the guide's change record or stays on the closed slice page), and the recording slice's Resolution section at close.

**Status: executed 2027-01-01, then split per maintainer refinement. Protocol content (record shape, proposals, completion, corrections) now lives in the [[Protocol]] page Recording section, with its amendment log there. Surface mechanics live in the global skill `pi/skills/memory-use/SKILL.md` (renamed from the recording-coordination-pages draft; Bindings names the shared-space `Projects/<project>/` rule). ADR deferred until observed usage exists (maintainer decision recorded above). This page stays open tracking only the deferred ADR review.**

## Evidence (observed usage since adoption)

- Protocol#Recording amendment log shows 8 entries on 2027-01-01 alone: the split from the skill draft, review trigger (a) firing with no amendment needed, the signoff-promotion rule, and three marker renames driven by a measured index collision (`status` inline attribute overriding frontmatter).
- Slices recorded under the protocol: task identifiers, frontmatter contract, page naming, tag taxonomy, space migration, Protocol finalize. Two misfires of the wider regime are also on record: the unapproved agent status system built on trial text (removed by maintainer direction, 2027-01-01) and the lifecycle proposal built on it (withdrawn, page deleted).
- The deferred condition ("until observed usage") is therefore met in form: the protocol has been used, amended from use, and its review trigger fired. Usage is all same-day, so depth is thin even though breadth is real.

## Proposal

Run the repo ADR test now (CONTRIBUTING.md: trade-offs a future change could re-litigate, or constraints future work must respect; ADR drafted only at merge intent, never while the decision is still churning).

- **Option A, draft an ADR now.** A decision-level ADR (provisional adaptation regime, split homes, promotion-at-signoff rule) citing ADR-0023. Cost: freezes text that was amended 8 times on its first day; the marker churn alone shows parts still unsettled.
- **Option B, no ADR (recommended).** Record the ADR-test outcome on this page at close: the binding part (space holds working state, durable records graduate to repos) already lives in ADR-0023; the operational protocol stays living text in [[Protocol]]#Recording plus the memory-use skill, amendable in place. Reversal trigger: re-run the ADR test if the space gains a second project, the protocol text moves into a tracked repo file, or the surface is replaced.

On signoff: close this page with the outcome in Resolution, then close the parent [[Projects/agent-workspace/Todos/memory-rigor]] (threads task already promoted to top-level).
