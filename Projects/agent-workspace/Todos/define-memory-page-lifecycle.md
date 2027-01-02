---
tags:
  - todo
status: in-progress
opened: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Define memory page lifecycle

Depends on [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]].

Lifecycle questions, mechanics only:

- Done tasks are retained forever and the [[Projects/agent-workspace/Todos]] Done section grows unboundedly. Keeping the pages is settled; decide the presentation cutoff (query limit, archive folder, collapsed section) if any.
- Agent pages: when `updated` must change, what a finished pane leaves behind, and current-truth body vs changelog. `Agents/root` is the cautionary example: `status: active` and `updated: 2026-12-31` over a 24-bullet changelog containing superseded claims. The role-vs-instance keying decision itself lives in [[Projects/agent-workspace/Todos/finalize-coordination-protocol]]; this slice owns only lifecycle mechanics so the two do not duplicate.

Out of scope: agent keying and Decisions graduation (owned by [[Projects/agent-workspace/Todos/finalize-coordination-protocol]]).

## Considerations from the stigmergy research (2027-01-01, not settled)

Stigmergic traces do not expire on their own: a stale "active" or "open" page keeps stimulating work indefinitely (see [[Projects/agent-workspace/Todos/research-upstream-prior-art-for-rigor]]). Lifecycle mechanics should therefore treat freshness as a first-class field: every status-bearing page carries a semantic updated date, derived views (Board, Todos) surface age and can hide or flag rows past a threshold, and terminal pages leave open views after a stated window while remaining as records. Probe/scratch retirement is the corruption case of the same rule: an unbounded scratch trace pollutes the medium every later agent reads. Exact thresholds are decisions for this slice; the evidence supports having them, not any particular value (decay results in the literature are directional and mostly not statistically significant).

## Evidence (measured 2027-01-01)

- Todo counts by indexed status: 27 pages, open 14, done 13. The Todos Done section renders every done page (13 lines now, oldest resolved 2026-12-09), grouped by parent and sorted by resolved ascending. Nothing caps it; every future completion adds a permanent line.
- `Agents/root`: `status: active`, `updated: 2026-12-31`, task "Promotion checkpoint 3" for a session that ended long ago, over a body of dated accomplishment bullets containing superseded claims (draft PRs, queued fixes). `Agents/worker` by contrast is `status: done` with a one-line body. Protocol requires updating your page at start/block/handoff/finish, but says nothing about removing superseded body lines, and `updated` is hand-maintained with no stated bump rule.
- Freshness today: Board orders agent pages by `updated` descending and shows the date; Todos lines show `opened` (open/in-progress) or `resolved` (done). No view flags age, hides stale rows, or expires anything.
- No `Scratch/` pages and no probe pages currently exist. Protocol currently says scratch/probe retirement follows lifecycle rules and, when unsettled, to propose first: this slice is where that gets settled.
- Rename probe (earlier slice): no mechanism rewrites wikilinks, and folder moves break inbound links. An archive-folder presentation for done tasks would need page moves, so display-side capping is the cheaper mechanism.
- Field-collision evidence (2027-01-01): an inline attribute named `status` merged into the page index and overrode a todo page's frontmatter `status: done` until the marker was renamed (see [[Protocol]] amendments). Inline attributes and frontmatter share the page object field space.

## Proposal

Presenter: root session, 2027-01-01. Awaiting maintainer signoff; nothing below is adopted yet.

1. **Done presentation is capped, pages are never moved or deleted for age.** The Todos Done section shows the 10 most recently resolved done pages (display only) plus a line stating how many earlier done pages are retained and searchable. Done pages keep their paths, parent links, and status forever; an archive folder is rejected because moves break wikilinks (evidence above). Cap value 10 is a proposal parameter, not measured: alternatives 5 or 20.
2. **Terminal means immediately out of open views.** Flipping `status` to `done` is the whole retirement from open/in-progress views; no time window, because status is already an explicit terminal marker, unlike free-form traces in the stigmergy literature.
3. **Agent pages are current-truth, not changelogs.** Body carries only current status facts: current task, blockers, next steps, links. When a fact is superseded, the old line is edited or deleted in the same edit, not appended over. History lives in the agent-memory repo's git history (ADR-0024), not in the page body. Session narration (what a past session did) is not recorded; decisions and outcomes only.
4. **A finished pane never leaves `active` behind.** At session end the pane sets its page to `idle` (may resume later) or `done` (its task is finished and the pane is not expected back), clears or finishes the `task` line, and bumps `updated` in the same edit. Any edit to an agent page, frontmatter or body, bumps `updated` to that date. These mechanics apply under either keying outcome in [[Projects/agent-workspace/Todos/finalize-coordination-protocol]], so this slice does not block on the keying redesign.
5. **No age-based hiding or expiry of open work.** Age stays visible (dates on Todos lines, Board ordering by `updated`) but never hides, closes, or expires a page by itself; a threshold would silently bury live work, and the decay evidence is directional without a supported value. Revisit trigger: a concrete stale-page misfire in a view. Claim expiry for `in-progress` todos stays out of scope, owned by [[Projects/agent-workspace/Todos/finalize-coordination-protocol]] per the frontmatter contract.
6. **Scratch and probe pages are ephemeral by definition.** Pages under `Scratch/` or created as probes may be deleted by the pane that owns the slice, without maintainer signoff, once their purpose is served. This is the one exception to the Recording proposal gate on deletion; every other page type keeps the gate. If scratch content turns into a record, promote it to a proper page first, then delete the scratch copy. No such pages exist today (evidence above).
7. **Todo pages differ from agent pages on purpose.** Todo bodies are a phase record (problem, evidence, proposal, decision, resolution) and keep superseded phase sections as written; only agent pages are rewritten to current truth. Lifecycle retirement for todos is status-driven (rule 2), never body-driven.

Adoption at signoff, in one sweep: promote the settled rules to [[Protocol]] as canonical text (this page keeps the rationale and points there); cap the Done display in `Library/Todo Index` and the Todos page; rewrite `Agents/root` to current-truth form. Out of scope here: agent keying, Decisions graduation, claim owner/keying/expiry (all [[Projects/agent-workspace/Todos/finalize-coordination-protocol]]).

Open parameters for signoff: Done cap value (10 proposed); idle vs done boundary for a finished pane (rule 4 as drafted); whether Board should flag `active` pages whose `updated` is older than a threshold (proposed: no, rule 5).


