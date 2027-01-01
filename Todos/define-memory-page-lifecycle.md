---
tags:
  - todo
title: "Define memory page lifecycle"
status: open
opened: 2027-01-01
parent: "[[Todos/memory-rigor]]"
---

# Define memory page lifecycle

Depends on [[Todos/define-frontmatter-contract-per-page-type]].

Lifecycle questions, mechanics only:

- [[MCP Probe]] is a retained trial artifact (tag `mcp-probe`, `status: probe`) with no expiry. Decide a retirement rule for probe/scratch pages: delete, archive folder, or keep as evidence.
- Done tasks are retained forever and the [[Todos]] Done section grows unboundedly. Keeping the pages is settled; decide the presentation cutoff (query limit, archive folder, collapsed section) if any.
- Agent pages: when `updated` must change, what a finished pane leaves behind, and current-truth body vs changelog. `Agents/root` is the cautionary example: `status: active` and `updated: 2026-12-31` over a 24-bullet changelog containing superseded claims. The role-vs-instance keying decision itself lives in [[Todos/finalize-coordination-protocol]]; this slice owns only lifecycle mechanics so the two do not duplicate.

Out of scope: agent keying and Decisions graduation (owned by [[Todos/finalize-coordination-protocol]]).