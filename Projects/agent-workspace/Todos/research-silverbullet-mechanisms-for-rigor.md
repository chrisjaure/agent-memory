---
tags:
  - todo
title: "Research SilverBullet mechanisms for rigor"
status: done
opened: 2027-01-01
resolved: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Research SilverBullet mechanisms for rigor

One of two research slices that precede the rigor decisions; record findings with sources on this page before any dependent decision is taken.

Questions:

- The built-in Tags-and-Schemas skill: what `tag.define` schemas actually enforce (required fields, types, enums), how linting surfaces violations, and where schemas canonically live (Library code vs page prose).
- The Templates skill: whether page templates exist for our page types and what creating one would change.
- The Mentions skill: mention indexing, inbox retrieval, and behavior for identities, including who can be mentioned and resolved by whom.
- The Querying skill: what queries can select on (tags, frontmatter, built-in fields such as `created`/`lastModified`), and the limits already observed in this space (SLIQ projection deduplication, Lua pattern quirks).
- Whether SilverBullet offers rename/link maintenance for wikilinks when a page moves or is renamed, since several rigor decisions lean on page names as identifiers.

Scope: mechanisms as they exist in this space's SilverBullet version, verified live where cheap. Upstream project conventions and other spaces' prior art belong to [[Projects/agent-workspace/Todos/research-upstream-prior-art-for-rigor]].
## Findings

Verified live in this space on 2027-01-01 via the memory MCP tools (help/read/search/lua). Runtime: `system.getVersion()` returned `3.0.1-0-g1a4e3ad6-2026-11-26T10-51-36Z`, mode `rw`. Built-in skill sources consulted: `Library/Std/Docs/Tags and Schemas`, `Library/Std/Docs/Templates`, `Library/Std/Editor/Mentions`, `Library/Std/Docs/Querying`; API pages `Library/Std/APIs/Tag`, `Library/Std/APIs/Identity`, `Library/Std/APIs/Schema` (implementation blocks read directly). Status stays `open`; no adoption decision or recommendation is recorded here. Implications are flagged as implications only.

### tag.define schemas

- No custom schemas exist in this space: `Library/Config` does not exist (read returned "page not found"), and `index.tagSchema(t)` returned `nil` for every space tag tested: `todo`, `agent`, `decision`, `research`, `board`, `protocol`, `mcp-probe`, `research-index`. Space `tag.define` appears only in prose (search hits on this page and [[Projects/agent-workspace/Todos/memory-rigor]], none in Library code).
- Built-in schemas do exist and are loaded: `index.tagSchema("page")` returned a full JSON Schema (`type: object`, `additionalProperties: true`, per-field types; `perm` is an enum of `ro`/`rw`, `created`/`lastModified` strings marked `readOnly`, `recipients`/`authors` typed as identity lists). `config.get({"tags"})` keys are only built-ins (22 keys: `page`, `task`, `item`, `meta/template/page`, etc.).
- What a schema can enforce (Tags and Schemas skill + API/Tag page, read live): types via `schema.string()/number()/boolean()/date()/array()/nullable()`, enums via `schema.enum({...})`, wikilink refs via `schema.ref(tag)`, tag/identity formats via `schema.tags()`/`schema.identities()`; required fields via the JSON Schema `required` list, managed after the fact by `tag.setRequired(name, attribute, required)`; custom logic via `validate = function(o)` returning nil or an error string. `mustValidate: true` (default false) additionally drops failing objects from the index entirely, with errors to the log.
- Lint surfacing, verified live against the built-in `page` schema on a scratch page: frontmatter `displayName: 42` (schema expects string or null) made `space.lint("Scratch/LintProbe")` return one problem with `severity: "error"`, `source: "objects"`, message `displayName: Instance type "number" is invalid. Expected "string".`, and a rendered read reported `Lint: 1 problem(s)`. Control probes: `perm: bogus-value` and `aliases: just-a-string` produced no lint (indexed values were system-normalized to `perm: "rw"` and `aliases: []`), and `space.lint` on this page and on [[Projects/agent-workspace/Todos/memory-rigor]] returned `[]`. Note the index is asynchronous: the first lint call right after writing returned `[]` while console output showed the file still queueing for index; re-running after indexing gave the result above.
- Canonical location (skill + API/Tag): `tag.define` calls live in a `space-lua` block on `Library/Config` (loads before indexing, so `transform` sees every page) or another `Library/` page with a `-- boot: true` line; blocks on non-Library pages do not run. Page prose has no effect. The Workbench Data tab (`Workbench: Schema`) edits schemas in place and saves them to a managed block in `Library/Config`. Schema/validate changes need no reindex for lint, but `mustValidate` filtering and `transform` changes apply at index time (reindex command otherwise).
- Not verified live: creating a custom `tag.define` schema in this space. That would require creating/editing `Library/Config`, which is outside this slice's write scope (this page only), so enforcement for our own tags rests on the built-in-schema probe above plus the skill/API text.
- Implication (not a decision): today our tags enforce nothing; a page with a mistyped or missing frontmatter field lints clean unless a schema is defined for its tag.

### Templates

- Page templates present: exactly 3, all built-in under `Library/Std` (`Library/Std/Page Templates/Page Template`, `Quick Note`, `Slash Template`). Query: `index.pages("meta/template/page")`. No template exists for this space's page types (`todo`, `agent`, `decision`, `research`): none of the 3 carries those tags or frontmatter.
- Slash templates present: 18, all built-in under `Library/Std/Slash Templates/` (e.g. `code`, `query`, `table`, `tag-schema`, `caution-admonition`). Query: `index.pages("meta/template/slash")`.
- What creating one changes (Templates skill): a page tagged `meta/template/page` becomes a page template; its body (with `|^|` cursor marker and ${...} expressions evaluated at use) becomes the new page, with optional `suggestedName`, `confirmName`, `openIfExists`, `frontmatter:` literal block, `priority`, and optional `command`/`key` bindings. The `Page: From Template` command exists in this runtime (`system.listCommands()` keys include `Page: From Template`, `Page: Rename`, `Page: Batch Rename Prefix`). Template and slash commands register when scripts load: after creating or renaming a template page, the skill requires `system.reboot()` (or UI `System: Reload`) and confirmation via `system.listCommands()`.
- Not verified live: actually creating a custom template and rebooting (reboot is a runtime-wide side effect outside this slice's scope, and no template was created). Whether existing pages would be affected: templates only seed new pages; nothing in the skill text suggests retroactive changes to existing pages.
- Implication: adopting templates for our page types is currently unstarted work (create page under `Library/`, reboot, confirm command), not a configuration toggle on existing pages.

### Mentions and identity

- Identity registry in this space has exactly one entry: `system.invokeFunction("index.listIdentities")` returned `[{name: "admin", id: "@admin", detail: "you"}]`, and `system.listAccounts()` returned one account `{username: "admin", me: true, fullName: "agent-workspace"}`. `identity.own()` returned `{name: "admin", id: "@admin", detail: "you"}`. `config.get({"identities"})` returned `{}`: no `identity.define` calls exist in space config (API/Identity implementation: `identity.define(spec)` merges into config `identities`; `identity.own()` matches the `me` account username case-insensitively against `index.listIdentities`).
- Consequence for this space: `Agents/root` and `Agents/worker` exist as pages tagged `agent` (query `index.pages("agent")` returned both, with `status`/`task` frontmatter), but they are not registered identities. Only `@admin` resolves. Who can be mentioned is therefore currently: the account-backed identity (`admin`), plus any name added later via `identity.define` in Library config.
- Indexing and inbox retrieval (Mentions skill + API/Identity implementation, read live): `@name` mentions index as `at-mention` relations; frontmatter `recipients` index as `recipients` relations to identities. `identity.mentions(recipient?, {limit, offset})` queries both, excludes mentions inside completed tasks, sorts by page then position, and returns `{recipient, mentions, total, truncated}` (page one full round when `truncated`). Each entry carries `kind` (`mention` vs `page`), `page`, `ref`, `pos` (UTF-16 offset, not a line), `snippet`, `by` (signed authors), and `replyTo` (first signed author, otherwise `identity.own()`; page-recipient entries currently fall back to the current identity). Resolution of a queue entry: complete the containing task or remove/redirect the `@name` token; for `kind: "page"`, remove the name from `recipients`. Replies are page edits signed with a trailing `-- @name`; they are not external delivery.
- Live state: `identity.mentions(nil, {limit: 20})` and `identity.mentions("admin", ...)` both returned `total: 0, truncated: false`; `index.relations("at-mention")` returned 0 rows. So no mention queue exists in this space right now, and there were no live mentions to test resolution against. Wikilink backlinks do work: `index.relations("mention")` filtered `where r.to == "Todos/research-silverbullet-mechanisms-for-rigor"` returned 2 rows ([[Projects/agent-workspace/Todos/memory-rigor]], [[Projects/agent-workspace/Todos/decide-task-identifiers-uuid-vs-page-name]]).
- Not verified live: behavior of mentioning an unregistered name (e.g. `@root`) end to end, and whether an unregistered `@name` still indexes as an `at-mention` relation. Testing that would mean writing a mention into a real page (or a scratch page and polling the async index); not done here.
- Implication: mention-based addressing in this space currently routes only to `admin`; agent role pages are not addressable identities unless identities are defined for them.

### Querying (SLIQ/Lua)

- Sources verified by running them: `index.pages("todo")` (24 pages), `index.pages("agent")`, `index.libraryPages()`, `index.tags()` (19 tag objects), `index.relations("mention")` / `("at-mention")`. Per the Querying skill, also available: `index.tasks()`, `index.items()`, `index.headers()/paragraphs()/tables()/data()`, `index.objects(tag)`, `index.aspiringPages()`, and `index.tag "x"` / `tags.x` aliases.
- Selectable fields verified live: frontmatter fields (`name`, `status`, `title`, `opened`, `parent`, `resolved`, `agent`, `task`) and built-ins `created` and `lastModified` (sample: `2027-01-01T17:03:20.369` on todo pages), plus `ref`, `tags`. Clauses: `where` (with `==` only; a single `=` is a syntax error), `order by`, `group by`/`having`, `limit n[, offset]`, aggregates (`count`, `sum`, `array_agg`, ... via `index.aggregates()`), and projections `select p`, `select {a = p.a}`, `select table.select(p, "name", ...)`.
- Known limits from the Querying skill, consistent with what was seen: results are distinct after projection (rows equal on selected fields collapse; verified below in variant H); missing fields are nil, not errors; bare collections cap at 1000 rows with a `<truncated: ...>` marker; there is no `contains` (use `s:find("x", 1, true)`, `startsWith`/`endsWith`, `table.includes`); the index updates asynchronously (console showed "Queueing index for N file(s)" after writes, and one query needed a wait before the page appeared).
- The 2027-01-01 sparse-field quirk: REPRODUCED. On `index.pages("todo")` (24 pages; 9 carry `parent`, 5 carry `resolved`), counting rows with non-nil `parent`/`resolved` after projection:

  | Variant (exact shape) | Rows | With `parent` | With `resolved` |
  | --- | --- | --- | --- |
  | `from p = index.pages("todo") select {name=p.name, parent=p.parent, resolved=p.resolved}` | 24 | 0 | 5 |
  | same, field order swapped (`resolved` before `parent`) | 24 | 0 | 5 |
  | same with `limit 24`, or `order by p.name`, or `{ref=p.ref, ...}`, or `{name, status, parent, resolved}`, or `table.select(p, "name", "parent", "resolved")` | 24 | 0 | 5 |
  | `select {name=p.name, parent=p.parent}` (parent only) | 24 | 9 | n/a |
  | `select {name=p.name, resolved=p.resolved}` (resolved only) | 24 | n/a | 5 |
  | unfiltered both fields, no `name` key | 5 after dedup | 0 | 4 |
  | `where p.parent ~= nil select {name=p.name, parent=p.parent, resolved=p.resolved}` | 9 | 9 | 0 |
  | `where p.status == "open" select {name=p.name, parent=p.parent, resolved=p.resolved}` | 19 | 9 | 0 |
  | `where p.resolved ~= nil ...` (both fields) | 5 | 0 | 5 |
  | `select p` (whole object, unfiltered) | 24 | 9 | 5 |

  Reading: in an unfiltered multi-field projection that includes the sparse `resolved`, `parent` values vanish even though the same rows carry `parent` in whole-object selects and in parent-only or filtered projections. The `where p.status ~= "open"` variant also returned 5 rows with `parent` 0, but those 5 happen to be the resolved set, so it does not discriminate. Adding `limit`/`order by`/`ref`/`table.select` does not avoid it; filtering or projecting the whole object does. Root cause not determined (not investigated beyond these shapes).
  Implication: an unfiltered projection listing `parent` alongside another sparse field can silently under-report `parent`; whole-object selects or filtered/subset projections are the shapes observed to be safe.

### Rename and wikilink maintenance

- Tested live on scratch pages created for this test and then deleted (disclosed here per scope): `Scratch/RenameSource` plus `Scratch/RenameLinker` containing `[[Scratch/RenameSource]]` and `[[Scratch/RenameSource|aliased]]`. There is no rename function on the `space` Lua table (checked all 42 `space.*` keys: `writePage`/`deletePage` exist, no rename/move), and no page named with `renamePage` anywhere in the space's pages. The rename primitive is the `navigator.moveByRename(obj, newName)` syscall (aliases: `view.moveByRename`; describe text: "Renames the page, document or folder an object stands for").
- Result: after fetching the source page object from `index.pages()` and calling `navigator.moveByRename(obj, "Scratch/RenameSourceRenamed")` via lua (returned `ok: true`), the old page was gone, the renamed page existed with its content, and the linker page had BOTH wikilinks rewritten: plain `[[Scratch/RenameSourceRenamed]]` and aliased `[[Scratch/RenameSourceRenamed|aliased]]`.
- Second scratch round with frontmatter: a linker carrying `parent: "[[Scratch/RenameSource2]]"` in frontmatter plus a body link; after the same rename call, the frontmatter `parent` wikilink was also rewritten to the new name. So rename link maintenance covers body links, aliased links, and frontmatter wikilink values, at least for these shapes.
- UI commands also present in this runtime (`system.listCommands()`): `Page: Rename`, `Page: Rename Linked Page`, `Page: Batch Rename Prefix`, `Document: Rename Document`. Their interactive prompting was not exercised (headless lua/MCP context); only the syscall path was verified.
- Cleanup: all scratch pages (`Scratch/RenameSourceRenamed`, `Scratch/RenameLinker`, `Scratch/RenameSource2Renamed`, `Scratch/RenameLinker2`, `Scratch/LintProbe`) were deleted via `space.deletePage` and verified absent (`space.pageExists` returned false for each). No scratch pages remain.
- Implication: page names are not brittle identifiers under the syscall rename path; links (including `parent` frontmatter wikilinks) follow a rename. A plain filesystem move, or delete-plus-recreate, was not tested and should not be assumed equivalent.

### Open questions / not verified

- Custom `tag.define` enforcement for our own tags (types/enums/required on `todo` etc.): blocked by scope, since defining schemas requires creating `Library/Config`, and this slice may edit only this page. Evidence above is built-in `page` schema plus skill/API text.
- Creating a page/slash template for our page types end to end (command registration after `system.reboot()`): not executed; reboot side effect judged out of scope for a read-mostly research slice.
- Mentions to unregistered names: whether `@root`/`@worker` index as `at-mention` relations, and who (if anyone) receives them, untested; no unregistered identity is defined in this space.
- Interactive rename commands (`Page: Rename` prompts etc.) in the editor UI: not exercised headlessly. The `navigator.moveByRename` syscall path is verified.
- Quirk root cause and generality: reproduced for `parent`+ `resolved` on `todo` in this build; whether it affects other sparse-field pairs, other tags, or other projections (e.g. `group by` shapes; one group-by probe returned only the group keys) was not explored.
- Scale limits (1000-row cap, reindex duration): from skill text only; this space is far below those limits so they could not be observed cheaply.

## Resolution (2027-01-01)

Findings above answer this slice's questions for this space's SilverBullet version, verified live where cheap. Closed because the remaining gaps are decision-slice work, not more mechanisms research:

- Custom `tag.define` enforcement on our own tags: belongs to the conditional tag-schema follow-on under [[Projects/agent-workspace/Todos/memory-rigor]], created only if [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]] and [[Projects/agent-workspace/Todos/decide-tag-taxonomy-folder-vs-tag]] choose executable schemas.
- End-to-end page template creation and reboot: same follow-on territory; templates are an encoding choice, not a mechanism unknown.
- Mentions to unregistered names (e.g. `@root`): belongs to [[Projects/agent-workspace/Todos/decide-adopting-threads-pattern]], where identity resolution is the decision.
- SLIQ sparse-field quirk (parent+resolved): reproduced and query shapes recorded above; root cause/generality is a documented sharp edge for the decisions to design around (whole-object select or separate merged queries), not a blocker.
- Interactive rename UI: headless syscall path verified; UI path is not on any decision's critical path.
