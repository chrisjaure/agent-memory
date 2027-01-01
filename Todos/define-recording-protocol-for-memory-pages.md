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

Status of this section: PROPOSAL, amended 2027-01-01 per architect review (approve with changes; amendments applied, maintainer re-signoff pending on the amended text). Nothing here is settled until the maintainer approves it in session. On approval the settled text graduates per section 6 below (repo record as canonical home, pointer from [[Protocol]]); this task page then records the resolution and closes. Standing rule text does not remain inside a done task page.

### 1. What a delegated task record contains by default

- Problem statement: what is wrong, missing, or undecided, in current-truth terms.
- Evidence: observed current state only, each item carrying its primary source (page, file path, command and result, or URL). Verbatim quotations and measurements stay verbatim. Inferences go in Open questions or on a line explicitly marked `inference (unverified)` with premises named. Citing another page's claim inherits that claim's verification status; citation never upgrades a claim to observed state.
- Open questions: the decisions the record exists to get answered, stated as questions.
- Explicitly absent by default: endpoints, canonical homes, migration extents, deliverable shapes, and tool choices. Those are proposals (below), never defaults smuggled into a task body.

Worked example: the first draft of [[Todos/memory-rigor]] asserted a deliverable (conventions in [[Protocol]] plus a migration pass, no new tooling) that the maintainer had not approved. Under this protocol that sentence belongs under a Proposal heading, marked awaiting maintainer signoff, or not at all. The propose-first ban applies to assertions outside a marked Proposal section; naming possible options inside one is the section's purpose.

### 2. Assert vs propose

May assert without approval (evidence required):
- Observed current state, with source.
- Findings from research or live verification, with the query/command/URL that produced them.
- Quotations and measurements, kept verbatim where wording matters.

Must propose for maintainer approval first:
- Scope of work beyond the delegated ask, and any endpoint, canonical home, or extent choice.
- New page types, frontmatter fields, tag vocabularies, schemas, or naming rules.
- Deleting, renaming, or migrating pages or repo files (exceptions: scratch/probe retirement, whose rule is owned by [[Todos/define-memory-page-lifecycle]]; completed task pages are never deleted, per ADR-0024).
- Marking `status: done` on any task whose deliverable is a convention, protocol, schema, or scope decision that has not received maintainer signoff.
- Any sentence of the form "this will live in X / be done by Y" where X or Y was not in the ask, outside a marked Proposal section.

### 3. How proposal state is marked

- Proposals go under a `Proposal` (or `Proposal: <topic>`) heading whose first line is `Status: proposal, awaiting maintainer signoff`, stating what signoff is requested and what happens if approved. Evidence items live in the record's Evidence section per section 1 (no separate Findings heading unless a research page's shape needs one).
- A page makes no decision of its own merely by containing a Proposal section. Decision text enters a page (or the repo record it graduates to) only after signoff, and then the Proposal section is replaced by the decision, not left alongside it. Rejected proposals are removed in the same edit that records the outcome in the current-truth body.
- Page `status` frontmatter stays in its existing per-type vocabulary (owned by [[Todos/define-frontmatter-contract-per-page-type]]); proposal state is section-local, not a new status. Accepted limitation: sections are invisible to Board/Todos queries, so proposed text must never enter Evidence or canonical pages before signoff. Any frontmatter proposal flag is decided with the frontmatter slice, and only if section marking proves to be missed in practice.

### 4. Who may create, complete, retire

- Authority follows grants, not role names. Panes with write-capable memory grants (today: worker, Pattern A) may create and edit pages within their delegated slice. Panes with read/search-only memory grants (Pattern B; the five read-only roles today) cannot write the space as delegated subagents: their findings return to the delegating root session, which records them preserving returned evidence verbatim or clearly quoted, with attribution (role, session agentId where returned, date). (Launched directly via `bench agent`, the same definitions run as unrestricted root sessions; this rule governs delegation.) Note researcher is memory-read-only but may still write repo research files via its scoped tool.
- Each pane writes only its own slice/page (or its own agent page). That scoping is an instruction-level convention, not grant-enforced containment. Consolidation into shared leaf pages is the delegating root session's step after reading returned findings. [[Board]] and [[Todos]] are derived query views and are never hand-edited consolidation targets; claims that matter belong on pages those views query. [[Protocol]] receives consolidated text only once [[Todos/finalize-coordination-protocol]] settles its status; durable decisions graduate to repo records per ADR-0023. When the server is down: note it and proceed without the space (AGENTS.md opt-in rule).
- Who may complete: the maintainer signs off any decision-deliverable task (section 2). Otherwise the delegating root or the slice's worker may set `status: done`, and only with the full ADR-0024 record on the page: status done, `resolved` date, discharging change named, page retained. Retiring probe/scratch pages follows [[Todos/define-memory-page-lifecycle]], which owns delete-vs-archive-vs-retain; this protocol does not pre-decide it.

### 5. Corrections and supersession

- Superseded assertions are edited out of the current-truth body; the space clone's git history is the audit log (not repo git; fresh instances without the clone have no such history, per ADR-0024). No revision narration ("previously this said..."), except a one-line pointer where a reader arriving from an old link needs redirection. Renaming a page (as opposed to replacing a claim) is approval-gated per section 2 and owned by [[Todos/define-page-naming-conventions]].
- When a proposal is rejected or replaced, the Proposal section is rewritten or removed in the same edit that records the outcome; stale proposals are stale traces and mislead exactly like stale status.
- Claim conventions for overlapping work are deferred as one unit (location, fields, keying, release, expiry) to [[Todos/finalize-coordination-protocol]], with expiry/freshness mechanics in [[Todos/define-memory-page-lifecycle]]. This protocol deliberately does not settle mechanism or location. Until those slices decide, overlapping work follows existing practice: check [[Board]] before starting, record claims on one's own agent status page, one writer per page.

### 6. When to promote a decision to an ADR (apply at signoff, every time)

This section operationalizes the standing rule in CONTRIBUTING.md and docs/adr/README.md for decisions recorded in this space, so the ADR question is answered by test rather than remade per decision. The repo documents govern; this is a checklist, not a replacement.

At maintainer signoff on any decision, ask:
1. Could a future change plausibly re-litigate this? (A trade-off was weighed and an alternative lost.)
2. Does it constrain how future work must be done, beyond this task? (Other sessions will be bound by it.)
3. Is reversal costly, or would reversal without a record look arbitrary?

- Any yes: ADR candidate. It is drafted in the PR branch at merge intent (never maintained while still churning), lands accepted with the merge, is dated by the merging PR, is immutable afterward (supersede, do not rewrite), and is recorded at decision level without implementation detail, per docs/adr/README.md. Cardinality is per separable decision, not per PR. The PR description's Decisions section answers either way: draft the ADR, or state `No ADR: <reason>`.
- All no: living-document territory. The decision is recorded as a task resolution here plus, where it is durable working guidance, a guide/protocol section that future sessions can revise in place. Examples: per-type status vocabularies, naming rules, marking conventions.
- Not ADRs regardless: accepted limitations of a shipped mechanism (they live in architecture's known-limitations list and are pruned when fixed), and findings/measurements with no binding decision (they graduate to git history via the research index).

Worked applications:
- This recording protocol: it binds every future session that writes memory pages (test 2 = yes), so applying the test makes it an ADR candidate at graduation; the final call is made in the PR lane per CONTRIBUTING.md, not pre-settled here. Its operational text still lives in a living guide; an ADR would record the decision and its alternatives, not restate the protocol.
- [[Todos/decide-task-identifiers-uuid-vs-page-name]]: if the decision keeps or drops UUIDs space-wide, it binds all future pages and repo citations (tests 1 and 2 yes) and would likely be an ADR superseding part of ADR-0024. If it merely sets a link style, likely living-document only.
- [[Todos/define-frontmatter-contract-per-page-type]]: per-type field/status vocabularies are revisable conventions (living document), unless a schema-enforcement choice creates a binding constraint future work must respect, which would be its own ADR candidate.