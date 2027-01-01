---
tags:
  - todo
title: "Define memory-space rigor: IDs, tags, and frontmatter"
status: open
opened: 2027-01-01
---

# Define memory-space rigor: IDs, tags, and frontmatter

The coordination surface is adopted (PR #66 merged 2027-01-01), but its page conventions are seeding-era convenience, not decided rigor. Settle them before more pages accumulate conventions by copy-paste. This page is deliberately the first task page created without a UUID `id`, pending decision 1 below. Scope boundary: [[Todos/finalize-coordination-protocol]] owns agent-page keying, Decisions-page graduation, and where pane-facing usage lives; this task owns identifiers, tags, frontmatter fields, naming, and page lifecycle mechanics. Coordinate overlaps (stale agent pages) there, do not duplicate them here.

This page's own creation is part of the problem definition. Recording a task is itself an act that can smuggle unapproved choices (scope, endpoint, canonical home, migration extent) into the space as if settled; the first draft of this page did exactly that with an invented deliverable. Rigorous guidelines must therefore cover how pages are recorded, not only the shape of pages after creation: a delegated "create a task about X" means record the problem and the open questions, and surface scope or endpoint choices for maintainer approval instead of asserting them in the task body.

## 0. First step: research prior art, before any decision below

Nothing in sections 1-5 is settled by assertion on this page. Before deciding any of them, research prior art and record findings with sources under this section:

- **SilverBullet's own mechanisms**: the built-in Tags-and-Schemas, Templates, Mentions, and Querying skills/docs; what `tag.define` schemas and linting actually enforce, and where schemas canonically live (Library code vs page prose).
- **Upstream implementations**: Zef's Threads and Agent Messaging libraries (section 5), and other community agent-memory setups using SilverBullet as shared agent memory (schemas, linting, semantic search, mentions inbox).
- **This workspace's own record**: why UUIDs were introduced (ADR-0024, the retired `TODO.md` convention and its git history), what ADR-0023 already decided about this surface's scope, and the known limitations recorded in `docs/architecture.md`.
- **The maintainer's external notes space**: its existing conventions for schemas, linting, and search over agent memory, as prior art this space either adopts or deliberately diverges from.

Decisions below get made only after that research is on the page, and scope or endpoint choices get maintainer approval before being recorded as settled anywhere.

## 1. Identifiers: UUID `id` vs page name

Current state: 11 of 14 task pages carry a UUID `id`; the 3 pre-UUID seeded tasks have none, so the field is already optional in practice. Nothing queries by `id` today (the [[Todos]] tables and [[Library/TodoChart]] select name/title/status/dates), yet citations still use UUIDs: the research probe page references its task as `todo: e8c53b30-...` in frontmatter, [[Todos/scheduling-primitive]] mentions `66a9f309-...` in prose, and repo documents cite short UUIDs (e.g. `996319e6` in five agent definitions; `e8c53b30` in `docs/personas.md`, `docs/malleability-slope.md`, `docs/architecture.md`). Repo-side citations cannot use wikilinks, and `docs/architecture.md` records that UUID citations resolve only while this server is up.

Decide:

- Drop `id` entirely: in-space references are wikilinks (`[[Todos/agent-effort-control]]`), repo references cite the page path as text. Verify what a page rename does to wikilinks in this space before relying on it.
- Keep `id` only as an external citation key for repo documents, with a rule that in-space references always use wikilinks (replace the UUID-valued frontmatter/prose references above).
- Keep both with distinct jobs, and state the jobs in [[Protocol]].

Either way, enumerate the migration: existing `id` fields, repo short-UUID citations, `TODO.md` ("New tasks get a fresh UUID"), and the architecture known-limitation about resolving task identifiers.

## 2. Tags: what earns a tag

Current tags mostly duplicate the folder a page sits in, or exist exactly once: `todo` (14 pages, all under `Todos/`), `agent` (2, under `Agents/`), `decision` (1, under `Decisions/`), `research` (1, under `Research/`), plus singletons `board`, `protocol`, `todo-index`, `research-index`, `mcp-probe`. Meanwhile `index` and [[Library/TodoChart]] carry no tags at all, and `Library/Std/` holds 80 system pages outside the convention. So tagging is currently "tag what was seeded", not a taxonomy.

Decide (and write as surface guidance in [[Protocol]]):

- Folder vs tag as the type system: is `Todos/` the namespace and `todo` redundant, or are tags the query mechanism and folders presentational? Queries today use `index.pages("todo")` etc., so state which is canonical if they ever disagree (page moved, tag forgotten).
- When a tag earns its existence: queried by a live table/schema, cross-folder classification, or a state-machine vocabulary. Singleton-object tags (`board`, `protocol`, index pages) presumably fail that bar; say so or justify them.
- Whether tag schemas (SilverBullet Templates/Tags-and-Schemas skill: required fields, types) should define each tag's frontmatter, or whether a documented minimal field list is enough until a query actually needs enforcement.

## 3. Frontmatter fields

- `title` duplicates the H1 and the page name on every task page, and the [[Todos]] table displays `p.title` while linking by page name: renaming one without the others drifts silently. Decide whether `title` exists at all, or is derived.
- Date fields have three names for similar jobs: `opened` (todo), `started` (research), `updated` (agent, hand-maintained). `Agents/root` still says `updated: 2026-12-31` and `status: active` with a checkpoint-3 task line, while its body is a 24-bullet changelog containing superseded claims (e.g. server-only MCP grants, the since-removed seed template). Built-in `created`/`lastModified` exist but reset on clone checkout (all 14 todos currently share one timestamp), so they cannot replace semantic `opened` for imported pages; decide per field: semantic frontmatter vs built-in vs dropped.
- `status` vocabularies are implicit per type and mutually inconsistent: todo `open`/`done`, agent `active`/`blocked`/`idle`/`done`, research `active`, decision `accepted`, probe `probe`. Define the enum per tag, or state explicitly that values are illustrative.
- Research pages reference their task by UUID in frontmatter (`todo: e8c53b30-...`) instead of a link; imported task bodies carry repo-relative links (`docs/research/...`) that do not resolve inside this space. Decide the link policy: wikilinks in-space, repo paths as plain text naming the repo.

## 4. Naming and lifecycle

- Page naming is mixed: kebab-case under `Todos/`, date-prefixed under `Decisions/` and `Research/`, Title-case `Board`/`Protocol`, lowercase `index`. Pick per-folder rules and a rename procedure (what updates: wikilinks, repo citations, `title` fields).
- [[MCP Probe]] is a retained trial artifact (tag `mcp-probe`, `status: probe`) with no expiry. Decide a retirement rule for probe/scratch pages: delete, archive folder, or keep as evidence.
- Done tasks are retained forever and the [[Todos]] Done section grows unboundedly. Keeping the pages is settled; decide the presentation cutoff (query limit, archive folder, collapsed section) if any.
- Agent pages: lifecycle mechanics only here (when `updated` must change, what a finished pane leaves behind, current-truth body vs changelog). The role-vs-instance keying decision itself lives in [[Todos/finalize-coordination-protocol]].

## 5. Conversations: the Threads pattern (upstream, 2026-12-13)

Source: [AI] Idea: Threads (community.silverbullet.md/t/ai-idea-threads/4650), Zef's proposal plus a working Library implementation (thread schema, `thread.*` Lua API, mentions-as-inbox, identities; companion Library/Agent Messaging for identities and assignments). Thread participants in that discussion include the maintainer (posts arguing for handyman-agent translation for worker-role humans).

What it gives this space:

- A page type we lack: an append-only conversation page (`Threads/YYYY-MM-DD-<slug>`, tag `thread`, messages separated by `---` under ` **sender** (timestamp):` headers, newest last). Today multi-party back-and-forth has no home, which is part of why `Agents/root` accreted a changelog body: operational narrative had nowhere else to go.
- Mentions as the inbox: `@identity` in a message body means "needs attention", removed (`@name` to `name`, transcript kept readable) only after that identity responds. That is a polling primitive we do not use; our [[Protocol]] instead tells agents to check [[Board]] before overlapping work. Decide whether mentions supplement or replace board-checking for handoffs, and what an identity is here (role? instance? subagent panes currently cannot write memory pages at all: read/search only, so thread participation would be root/worker/human unless grants change). Zef's caveat applies verbatim: sender names are self-declared, not authentication or authority.
- Graduation with a conflict problem: threads are ephemeral; durable conclusions graduate into canonical pages (Decisions, task pages) with a link back. A discussant (maxxflyer, post 8) names the hard step: two threads concluding differently and both writing the same canonical page. Last-write-wins loses the reasons; keeping both with thread links preserves them. That policy question is the same one [[Todos/finalize-coordination-protocol]] already carries for Decisions pages, so settle it once, for threads and plain sessions alike.
- Vocabulary alignment pressure: the upstream thread schema uses `started`/`ended` dates, `status: open/resolved`, and `displayName` as the title field, where this space uses `opened`/`resolved`, `open/done`, and `title`. If Threads are adopted here, decide per field: adopt upstream names, map them, or diverge on purpose. The same schema-first move (tag defines status enum + date fields) is available for our `todo`/`agent` tags under decision 2.
- No UUIDs: threads are identified by dated slug page name, reinforcing decision 1's drop-`id` direction.

Implementation notes from the thread, if adopted: one implementer (lutzky) reports `resolveMentions` cannot yet resolve only the mentions inside a single comment when replying in an ordinary document, and compensates for mention-polling with a cron job on a cheap model ("ralph loop"). Our panes poll on session start only; headless polling is already known-blocked (codemode approval gate).

Decide: adopt Threads here (import the Library, with what identity/grant changes?), defer until pane write-grants exist, or keep conversation in chat/agent pages and record why not.


