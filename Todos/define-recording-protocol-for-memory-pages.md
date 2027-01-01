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

## Proposal: recording protocol (awaiting maintainer signoff, 2027-01-01)

Status of this section: PROPOSAL. Nothing here is settled until the maintainer approves it in session; on approval this section becomes the protocol and this banner is removed.

### 1. What a delegated task record contains by default

- Problem statement: what is wrong, missing, or undecided, in current-truth terms.
- Evidence: observed current state only, each item carrying its source (page, file path, command and result, or URL). Label each item verified-live, cited, or inference when the distinction matters.
- Open questions: the decisions the record exists to get answered, stated as questions.
- Explicitly absent by default: endpoints, canonical homes, migration extents, deliverable shapes, and tool choices. Those are proposals (below), never defaults smuggled into a task body.

Worked example: the first draft of [[Todos/memory-rigor]] asserted a deliverable (conventions in [[Protocol]] plus a migration pass, no new tooling) that the maintainer had not approved. Under this protocol that sentence belongs under Proposals, marked as awaiting signoff, or not at all.

### 2. Assert vs propose

May assert without approval (evidence required):
- Observed current state, with source.
- Findings from research or live verification, with the query/command/URL that produced them.
- Quotations and measurements, kept verbatim where wording matters.

Must propose for maintainer approval first:
- Scope of work beyond the delegated ask, and any endpoint, canonical home, or extent choice.
- New page types, frontmatter fields, tag vocabularies, schemas, or naming rules.
- Deleting, renaming, or migrating pages or repo files; completing a task on the maintainer's behalf where completion implies the decision under it.
- Any sentence of the form "this will live in X / be done by Y" where X or Y was not in the ask.

### 3. How proposal state is marked

- Findings go under a Findings heading; proposals go under a Proposal heading whose text states what signoff is being requested and what happens if approved.
- A page makes no decision of its own merely by containing a Proposal section. Decision text enters a page (or the repo record it graduates to) only after signoff, and then the Proposal section is replaced by the decision, not left alongside it.
- Status vocabulary stays the page's own (open/done); "proposed" is section state, not a new global status. (If experience shows section state gets missed, revisit with a frontmatter flag as its own small decision.)

### 4. Who may create, complete, retire

- Root and worker panes may create and edit pages within their delegated slice. Read-only panes (advisor, architect, comment-sicko, researcher, reviewer) cannot write the space; their findings return to root, and root records them with attribution. A delegated "create a task about X" to a read-only pane therefore means root creates it from the pane's returned text.
- Each pane writes only its own slice/page (or its own agent page). Consolidation into canonical pages (Todos index, Protocol, Board) is root's step after reading the returned findings.
- Completion requires resolution evidence on the page (what was decided or delivered, and the discharging change), per ADR-0024. Retiring probe/scratch pages follows the lifecycle slice, not ad-hoc deletion.

### 5. Corrections and supersession

- Superseded assertions are edited out of the current-truth body; git history is the audit log. No revision narration ("previously this said..."), except a one-line pointer where a reader arriving from an old link needs redirection.
- When a proposal is rejected or replaced, the Proposal section is rewritten or removed in the same edit that records the outcome; stale proposals are stale traces and mislead exactly like stale status.
- Claim trace for overlapping work (stigmergy consideration above): before starting on a shared page, the agent records who/when on that page or the Board and re-reads it immediately before acting; exact fields to be settled with [[Todos/finalize-coordination-protocol]], which owns agent keying.