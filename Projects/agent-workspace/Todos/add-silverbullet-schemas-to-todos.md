---
tags:
  - todo
status: done
opened: 2027-01-02
resolved: 2027-01-02
---

# Add SilverBullet schemas to todos

Encode the todo frontmatter contract from [[Protocol]] (Page frontmatter) as executable SilverBullet tag schemas, so conformance is linted/enforced by the space instead of resting on convention alone.

## Evidence

- The contract is already decided and canonical in [[Protocol]]: `tags: [todo]`, `status: open | in-progress | done`, `opened` (date, required), `resolved` (date, required exactly when `status: done`), `parent` (quoted wikilink, when nested); no `title`, no `id`.
- [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]] recorded this encoding as its conditional follow-on slice: "encoding this contract as executable tag schemas (a conditional follow-on slice, created only if the decision goes that way)".
- [[Projects/agent-workspace/Todos/research-silverbullet-mechanisms-for-rigor]] verified live that `tag.define` schemas can enforce field types, enums, and required fields, with lint surfacing violations; it also recorded that no custom schemas existed in this space yet at that time.
- Checked live 2027-01-02: `index.tagSchema` returns nil for `todo`, `research`, and `decision`. All 28 `todo` pages (including this one) currently conform on checked fields: `status` only `open`/`in-progress`/`done`, `opened` present on all, `resolved` present exactly on `done` pages, `parent` only as quoted wikilinks, no `title`/`id` anywhere. `Library/Config` exists with an empty user `space-lua` block (`-- boot: true`), the canonical home for `tag.define`.

## Implementation

Signed off by maintainer 2027-01-02. Canonical enforcement note promoted to [[Protocol]] (Page frontmatter); executable schema lives in [[Library/Config]].

- Defined in the user `space-lua` block on [[Library/Config]] (`tag.define` for `todo`; the block reloads without errors): `status` enum (`open | in-progress | done`), `opened`/`resolved` dates, `parent` as a ref to a `todo` page, `status` and `opened` required, and a `validate` function enforcing `resolved` present exactly when `status` is `done`. Lint-only by design (no `mustValidate`): a non-conforming todo surfaces a lint warning instead of dropping out of index-backed views.
- Maintainer direction 2027-01-02: the schema does not forbid `title`/`id`; that clause of the contract is deliberately not encoded.
- Verification 2027-01-02: `index.tagSchema("todo")` returns the schema as written; `space.lint` is clean on all 28 `todo` pages (no remediation needed); a scratch probe page (deleted afterwards, absence verified) confirmed lint catches a bogus `status` and both `resolved` branches.

## Open questions

- Scope beyond `todo`: encode the `research`/`decision` contracts from [[Protocol]] as follow-on schemas? (Maintainer's call; out of scope here.)
- Follow-on candidate: maintainer may later direct schemas for `research`/`decision` (see scope bullet above).

## Postscript: transforms and per-client indexes (2027-01-02)

The done-todo decoration `transform` (added after this task closed, recorded in [[Protocol]]) only reindexed the MCP runtime client; the maintainer's client showed no change until a manual **Space: Reindex** there. Indexes are per client: after changing a `transform` in [[Library/Config]], each client must reindex for existing pages to pick it up. Pages edited afterwards index with the new transform regardless.
