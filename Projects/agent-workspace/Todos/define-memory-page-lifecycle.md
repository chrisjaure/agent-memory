---
tags:
  - todo
title: "Define memory page lifecycle"
status: open
opened: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Define memory page lifecycle

Depends on [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]].

Lifecycle questions, mechanics only:

- [[MCP Probe]] is a retained trial artifact (tag `mcp-probe`, `status: probe`) with no expiry. Decide a retirement rule for probe/scratch pages: delete, archive folder, or keep as evidence.
- Done tasks are retained forever and the [[Projects/agent-workspace/Todos]] Done section grows unboundedly. Keeping the pages is settled; decide the presentation cutoff (query limit, archive folder, collapsed section) if any.
- Agent pages: when `updated` must change, what a finished pane leaves behind, and current-truth body vs changelog. `Agents/root` is the cautionary example: `status: active` and `updated: 2026-12-31` over a 24-bullet changelog containing superseded claims. The role-vs-instance keying decision itself lives in [[Projects/agent-workspace/Todos/finalize-coordination-protocol]]; this slice owns only lifecycle mechanics so the two do not duplicate.

Out of scope: agent keying and Decisions graduation (owned by [[Projects/agent-workspace/Todos/finalize-coordination-protocol]]).

## Considerations from the stigmergy research (2027-01-01, not settled)

Stigmergic traces do not expire on their own: a stale "active" or "open" page keeps stimulating work indefinitely (see [[Projects/agent-workspace/Todos/research-upstream-prior-art-for-rigor]]). Lifecycle mechanics should therefore treat freshness as a first-class field: every status-bearing page carries a semantic updated date, derived views (Board, Todos) surface age and can hide or flag rows past a threshold, and terminal pages leave open views after a stated window while remaining as records. Probe/scratch retirement is the corruption case of the same rule: an unbounded scratch trace pollutes the medium every later agent reads. Exact thresholds are decisions for this slice; the evidence supports having them, not any particular value (decay results in the literature are directional and mostly not statistically significant).