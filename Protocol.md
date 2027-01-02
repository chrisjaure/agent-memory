
# Coordination protocol

This space holds task and decision state for the projects under `Projects/<project>/`, and humans read rendered boards here instead of raw session output.

## Human surface

[[Board]] is the presentation surface: live query tables over decision pages, no hand editing. If a decision matters, it belongs on a page the board queries, not in chat.

## Status-bearing things live here

Anything whose main content is a status belongs in this space, not in git: flipping status is a page edit, not a commit. That covers [[Projects/agent-workspace/Todos]] (one tagged page per task under `Projects/<project>/Todos/`, `status` field; the page path is the identity and there is no `id` field (see Identifiers below); when done, set `status: done` and add a `resolved` date, and keep the page). Record durable decisions as their own page under `Projects/<project>/Decisions/`, tagged `decision`, with a `status` field. Durable decisions graduate: a Decisions page is a working note, and at signoff its canonical text moves to a repo record (an ADR when CONTRIBUTING.md's ADR test fires, otherwise the relevant living doc), leaving the space page as a short accepted pointer to that record. Space-convention rules are the exception: their canonical home is this page (Recording and Page tags above). Research findings live here as pages under `Projects/<project>/Research/`, tagged `research`: `status: open` while live, `status: archived` with a `resolved` date once closed (maintainer direction 2027-01-02; durable decisions still graduate to repo records). This surface holds working state, not the permanent record (ADR-0023).

## Recording

What a page must contain to steer later agents who were not in the session that wrote it. The failure mode this suppresses is smuggling unapproved choices into shared state as settled fact, or closing work without the required signoff and record. How to operate the surface itself (project folders, read/edit discipline, grants) lives in the `memory-use` harness skill, not here.

### Record shape

- Problem first: what is undecided or unobserved, in plain terms.
- Evidence: primary sources only (measurements, verbatim quotes, query output). Label inferences: `inference (unverified)` plus premises.
- Open questions: decisions still needed, each with whose call it is.
- Pages record decisions and outcomes, never narration of how a session ran.

### Proposals

- Unapproved scope, endpoints, canonical homes, schemas, tool choices, and deliverable shapes go only under a `Proposal` heading (the heading itself marks the text unapproved; no status attribute is needed there). Provisional decisions in permanent documentation are marked by an inline attribute in the heading line (`[decision: provisional]`); this marker is for permanent documentation only, not task logs or research pages (their `Proposal`/`Decision` headings carry the status themselves); never by a prose status line.
- Proposal state is section-local. Never invent frontmatter statuses for it, and never let proposed text into Evidence sections.
- On signoff, replace the Proposal with the decision. On rejection, remove it in the same edit. No stale proposals left standing.
- Unsure if something is scope creep? It goes in a Proposal.
- Deleting, renaming, or migrating pages, and creating new page types, frontmatter fields, tags, or naming rules, are likewise proposal-gated. (Scratch/probe retirement follows Completion below.)

### Completion

- Decision-bearing tasks (conventions, protocols, schemas, scope) close only with maintainer signoff. At signoff, the canonical decision text is promoted to its permanent home (the Protocol page for space conventions); the task page retains the rationale and points at it, rather than remaining the only home. Other tasks close with the project's full completion record: whatever fields that project requires (dates, discharging change), recorded on the retained page.
- Completed pages are kept as the record, never deleted. Retirement of scratch or probe pages follows the project's lifecycle rules; when unsettled, propose first.

### Decisions and corrections

- Supersede claims by replacing the text in place; citing a page inherits its verification status and never upgrades a claim.
- At signoff on a recorded decision, run the project's own decision-record test (if it has one) and note the outcome in one line on the page.

### Amendments

Amend this section in place when observed usage shows a rule wrong, costly, or missing. Append a one-line amendment log entry (date, change) when you do.

- 2027-01-01: recording sections added here (split from the global skill draft; surface mechanics live in the `memory-use` skill).
- 2027-01-01: review trigger (a) fired (first two decision slices signed off and recorded under this protocol: task identifiers, frontmatter contract); no amendment needed, no misfires observed.
- 2027-01-01: maintainer direction: future decision slices promote canonical text to a permanent home at signoff, not only record it on the todo page (naming slice was the motivating case).
- 2027-01-01: section status marker formalized as an inline attribute (`[status: proposal]` / `[status: provisional]`) replacing prose status lines, for a consistent marker (maintainer preference).
- 2027-01-01: marker field renamed to `[sectionStatus: proposal]` / `[sectionStatus: provisional]`: an inline attribute named `status` merges into the page index and overrode a todo page's frontmatter `status: done` (measured live; the page re-queried as `provisional`).
- 2027-01-01: `[sectionStatus: proposal]` dropped as redundant: a `Proposal` heading already marks its text unapproved (maintainer direction); the attribute remains only for provisional sections.
- 2027-01-01: marker renamed to `[decision: provisional]` and restricted to permanent documentation (maintainer direction); task logs and research pages do not carry it, their `Proposal`/`Decision` headings mark status themselves.
- 2027-01-01: Protocol finalized by maintainer signoff: Decisions graduation rule stated, Scope rewritten as the shared multi-project space, stale UUID sentence replaced, and Identifiers / Page frontmatter / Page naming canonical sections added (graduate-rigor-decisions discharged).
- 2027-01-02: maintainer direction: research findings no longer graduate to repo records; they live as Research pages here (status open/archived), and the researcher subagent saves reports directly to this space.
- 2027-01-02: Page frontmatter research enum corrected to `open | archived` (stale `active | done` after the research-home move; architect review on PR #71).
- 2027-01-02: Research contract encoded as a lint-only tag schema in [[Library/Config]] (maintainer chose lint + archived decoration over lint alone; no `mustValidate`, mirroring todo).
- 2027-01-01: agent status page system removed by maintainer direction (never signed off); nothing replaces it. Agent pages deleted, Board/index agent sections removed, `agent` type tag retired.
- 2027-01-01: claim discipline defined for `in-progress` (root/maintainer claims, manual reset on abandonment, not a lock or lease; [[Projects/agent-workspace/Todos/define-task-allocation-claim-discipline]]).

## Page tags [decision: provisional]

Adopted 2027-01-01 for trial in practice: amend this section in place when observed usage shows a rule wrong, costly, or missing. Rationale and trial tracking: [[Projects/agent-workspace/Todos/decide-tag-taxonomy-folder-vs-tag]]. Review triggers: the first new tag created under these rules, any tag/folder mismatch surfacing in a view, or the Protocol finalize rewrite.

- Folder and tag have different jobs; neither alone is the type system. The folder is the page's one location (Space Tree navigation, project ownership, path identity); the tag is machine classification for membership queries across folders and projects. For authored content pages the two must agree (a `todo`-tagged page lives under its project's `Todos/`); disagreement is a defect to repair, because views read tags and the tree reads location.
- Tags emerge from use, then get formalized. A tag may be introduced when a real distinction is needed for an actual page; it earns permanence when a second instance or a query consumer appears. Pre-creating tags ahead of use is rejected. Creating tags is proposal-gated under Recording above.
- Type tags (`todo`, `research`, `decision`) exist because live views query them. A tag whose consumers disappear gets retired.
- Do not tag specific singleton pages that have stable names. Untagged is valid for landing and human pages and for `Library/` executable pages.
- State lives in status fields, not ad hoc tags. Multiple tags on one page only when each tag independently passes the emergence rule for that page.
- Formalize in levels: tag first, frontmatter fields only when a query demonstrably needs to filter, group, or sort by an attribute, tag schemas last only on observed invalid values or a concrete validation payoff.

## Identifiers

- The page path is the identifier. Task pages carry no `id` field.
- In-space references are wikilinks using the full page path.
- Repo references link to the page's blob URL in the space's git repo (`agent-memory`), with the page slug as link text; bare URLs where Markdown links are inert (comments, scripts). A rename breaks these plain citations silently, so renames are proposal-gated and need a repo-wide search first (see Page naming).

## Page frontmatter

Per-type contracts. Status enums are normative here, not illustrative.

- **todo**: `tags: [todo]`, `status: open | in-progress | done`, `opened` (date, required), `resolved` (date, required exactly when `status: done`), `parent` (quoted wikilink, when nested). `in-progress` is the claim state, set on allocation by root or maintainer and reset to `open` on abandonment by the claimer or maintainer; it is not a lock or lease. The todo contract is encoded as a lint-only tag schema in [[Library/Config]] (no `mustValidate`): violations surface as lint warnings without dropping pages from index-backed views. Done todos also carry a `check` icon decoration, a `todo-done` class, and `tree.hide` via the same definition's `transform` (still reachable via picker, search, and links; dimmed under the tree's All segment).
- **research**: `tags: [research]`, `status: open | archived`, `started` (date), `resolved` (date, required exactly when `status: archived`), `task` (quoted wikilink to its todo). The contract is encoded as a lint-only tag schema in [[Library/Config]] (no `mustValidate`), which also decorates archived pages with an archive icon; archived pages stay in the tree.
- **decision**: `tags: [decision]`, `status` field; `accepted` once the page is a graduated pointer (see Status-bearing things above).
- Dates `opened`/`started` are semantic and survive clone checkout; built-in timestamps reset on checkout and do not replace them.
- Link policy: in-space references are wikilinks, quoted in frontmatter; repo paths outside the space follow Identifiers above.
- Other page types have no contract until their own decision defines one. Do not invent fields by analogy.

## Page naming

Applied in order; the first two are special cases of the default:

1. Chronological record folders (`Research/`, `Decisions/`): `<YYYY-MM-DD>-<kebab-case-slug>`.
2. Work-item pages (`Todos/`): `<kebab-case-slug>`, no date prefix.
3. Default, all other pages: Title Case (every word capitalized except minor joining words not first or last). The project segment stays kebab-case.

## Scope

Shared coordination space for every project under `Projects/<project>/`. Short-lived exchange lives in chat; anything needed later belongs here: task status, working decision notes, and research in progress. Permanent records graduate to repos (see Status-bearing things above).
