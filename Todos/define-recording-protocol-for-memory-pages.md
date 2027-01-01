---
tags:
  - todo
title: "Define recording protocol for memory pages"
status: open
opened: 2027-01-01
parent: "[[Todos/memory-rigor]]"
---

# Define recording protocol for memory pages

This slice is first because it governs how the other rigor slices, and future memory pages, get recorded.

Question: when an agent records a task or page in this space, which choices may it assert on its own (observed current state, with evidence) and which must it propose for maintainer approval first (scope, endpoint, canonical home, migration extent)?

Why this exists, as a worked example: the first draft of [[Todos/memory-rigor]] asserted a deliverable (conventions in [[Protocol]] plus a migration pass, no new tooling) that the maintainer had not approved. Recording a task is itself an act that can smuggle unapproved choices into the space as if settled. A delegated "create a task about X" should mean: record the problem and the open questions, surface scope or endpoint choices for approval, and do not embed invented endpoints, homes, or extents in the task body.

Decide:

- The default content of a delegated task record (problem statement, evidence, open questions), and what a task may assert without approval.
- Approval checkpoints: which decisions inside a page are proposals until the maintainer signs off, and how that state is marked on the page.
- Who may create, complete, and retire pages, and how superseded assertions on a page get corrected (current truth, not revision narration).

No dependencies. Nothing else in the rigor set gets recorded as settled until this protocol exists; the slices below currently record problems and questions only, by design.

## Considerations from the stigmergy research (2027-01-01, not settled)

Pages in this space function as stigmergic traces: later agents act from what earlier agents left behind, often without the author present. Evidence in [[Todos/research-upstream-prior-art-for-rigor]] says traces only coordinate when they are read, fresh, and attributable:

- A trace anyone may assert without evidence does not stay a private mistake; it stimulates other agents' later actions (information cascades). This strengthens the assert-only-observed-state rule above.
- Provenance belongs on the trace: author (role and instance), updated date, and evidence links, so a reader can weight it and a later writer can supersede it explicitly instead of contradicting it silently.
- Supersede, do not append contradictions: when a claim is replaced, the old claim comes out of the current-truth body (history remains in git), because readers presented with both have no principled way to choose.
- A claim on shared work should itself be a trace: claim before starting (who, when), re-read immediately before acting, release or hand off on completion. Exact fields are for this slice and [[Todos/finalize-coordination-protocol]] to decide together, not duplicate.