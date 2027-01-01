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