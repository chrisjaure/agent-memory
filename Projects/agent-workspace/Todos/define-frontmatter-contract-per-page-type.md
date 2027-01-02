---
tags:
  - todo
status: done
opened: 2027-01-01
resolved: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Define frontmatter contract per page type

Depends on both research slices.

Current inconsistencies to resolve per page type:

- `title` duplicates the H1 and the page name on every task page, and the [[Projects/agent-workspace/Todos]] table displays `p.title` while linking by page name: renaming one without the others drifts silently. Decide whether `title` exists at all, or is derived. (Upstream Threads use `displayName` for the same job.)
- Date fields have three names for similar jobs: `opened` (todo), `started` (research), `updated` (agent, hand-maintained). Built-in `created`/`lastModified` exist but reset on clone checkout (all 14 todos currently share one timestamp), so they cannot replace semantic `opened` for imported pages. Decide per field: semantic frontmatter vs built-in vs dropped.
- `status` vocabularies are implicit per type and mutually inconsistent: todo `open`/`done`, agent `active`/`blocked`/`idle`/`done`, research `active`, decision `accepted`, probe `probe`. Define the enum per type, or state explicitly that values are illustrative.
- Research pages reference their task by UUID in frontmatter (`todo: e8c53b30-...`) instead of a link; imported task bodies carry repo-relative links (`docs/research/...`) that do not resolve inside this space. Decide the link policy: wikilinks in-space, repo paths as plain text naming the repo.

Out of scope: encoding this contract as executable tag schemas (a conditional follow-on slice, created only if the decision goes that way) and agent page keying ([[Projects/agent-workspace/Todos/finalize-coordination-protocol]]).

## Evidence

Recorded 2027-01-01.

- `title` duplicates the H1 and page name on task pages; the [[Projects/agent-workspace/Todos]] table displays `p.title` while linking by page name, so the three can drift silently.
- Three date names for similar jobs: `opened` (todo), `started` (research), `updated` (agent, hand-maintained). Built-in `created`/`lastModified` reset on clone checkout (all todos share one timestamp after checkout), so they cannot replace semantic dates for imported pages.
- `status` vocabularies are implicit per type: todo `open`/`done`, agent `active`/`blocked`/`idle`/`done`, research `active`, decision `accepted`, probe `probe`.
- Research pages reference their task by UUID (`todo: e8c53b30-...`) instead of a link; imported task bodies carry repo-relative links that do not resolve in-space.
- Mechanisms (verified live, [[Projects/agent-workspace/Todos/research-silverbullet-mechanisms-for-rigor]]): `tag.define` schemas can enforce field types, enums, required fields, and lint surfaces violations; no custom schemas exist in this space yet.

## Decision: per-type frontmatter contract, no `title`
Canonical text: [[Protocol]] (Page frontmatter section).


Signed off by maintainer 2027-01-01. ADR test at signoff: no ADR (deferred until observed usage; maintainer decision recorded on [[Projects/agent-workspace/Todos/graduate-recording-protocol-to-repo-record]]). Adoption executed 2027-01-01: space `title` strip, view updates, and `in-progress` claim state done; repo side in [PR #67](https://github.com/chrisjaure/agent-workspace/pull/67).

- **todo**: `tags: [todo]`, `status: open | in-progress | done`, `opened` (date, required), `resolved` (date, required exactly when `status: done`), `parent` (quoted wikilink, when nested). No `title`, no `id` (pending [[Projects/agent-workspace/Todos/decide-task-identifiers-uuid-vs-page-name]]). `in-progress` is the claim state: an agent session flips `open` to `in-progress` when it starts work. Who holds the claim (owner field, keying, expiry) is not defined here; it belongs to [[Projects/agent-workspace/Todos/finalize-coordination-protocol]], which already owns claim location and fields.
- **research**: `tags: [research]`, `status: active | done`, `started` (date), `task` (quoted wikilink to its todo, replacing UUID references).
- **agent, decision, and probe types: not defined here.** Agent page keying and fields are pending the Agents redesign in [[Projects/agent-workspace/Todos/finalize-coordination-protocol]]; whether a decision page type exists at all is undecided; probe was the day-one MCP setup test page (`MCP Probe`, tag `mcp-probe`), which no longer exists, and zero pages carry that tag. Defining any of them now would pre-judge those calls, so this contract covers todo and research only.
- **No `title` field.** Display labels derive from the page name. Adoption strips `title` from existing pages and updates the Todos/Todo Chart views in the same change (no lingering dual state). The Todos open view currently matches `status: open` exactly, so it must include `in-progress` at adoption; Todo Chart already counts non-done as open.
- **`status` enums are normative per type**, documented in the per-project section of [[Protocol]], not illustrative. Encoding them as executable `tag.define` schemas is the conditional follow-on slice named above.
- **Date semantics:** `opened`/`started` are semantic creation dates in this space and survive clone checkout; that is why they stay frontmatter despite built-ins existing.
- **Link policy:** in-space references are wikilinks (frontmatter wikilink fields quoted); repo paths are plain text naming the repo and path; new in-space writing does not use repo-relative Markdown links. Imported bodies keep their links until touched.

## Resolution

Resolved 2027-01-01. Discharging change: [PR #67](https://github.com/chrisjaure/agent-workspace/pull/67) merged (agent-workspace), carrying the repo citation replacements for the `title` removal. Space-side adoption executed the same day: `title` stripped from all todo pages, Todos/Todo Chart views switched to name-derived labels, `in-progress` claim state added to the Todos views.




