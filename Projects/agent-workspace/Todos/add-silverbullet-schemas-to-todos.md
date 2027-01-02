---
tags:
  - todo
status: in-progress
opened: 2027-01-02
---

# Add SilverBullet schemas to todos

Encode the todo frontmatter contract from [[Protocol]] (Page frontmatter) as executable SilverBullet tag schemas, so conformance is linted/enforced by the space instead of resting on convention alone.

## Evidence

- The contract is already decided and canonical in [[Protocol]]: `tags: [todo]`, `status: open | in-progress | done`, `opened` (date, required), `resolved` (date, required exactly when `status: done`), `parent` (quoted wikilink, when nested); no `title`, no `id`.
- [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]] recorded this encoding as its conditional follow-on slice: "encoding this contract as executable tag schemas (a conditional follow-on slice, created only if the decision goes that way)".
- [[Projects/agent-workspace/Todos/research-silverbullet-mechanisms-for-rigor]] verified live that `tag.define` schemas can enforce field types, enums, and required fields, with lint surfacing violations; it also recorded that no custom schemas existed in this space yet at that time.
- Checked live 2027-01-02: `index.tagSchema` returns nil for `todo`, `research`, and `decision`. All 28 `todo` pages (including this one) currently conform on checked fields: `status` only `open`/`in-progress`/`done`, `opened` present on all, `resolved` present exactly on `done` pages, `parent` only as quoted wikilinks, no `title`/`id` anywhere. `Library/Config` exists with an empty user `space-lua` block (`-- boot: true`), the canonical home for `tag.define`.

## Proposal

- Define a `todo` tag schema covering the fields above, in the canonical schema location identified by the research above, and bring existing todo pages into conformance in the same change.

## Open questions

- Scope: `todo` pages only (as titled), or `research`/`decision` contracts from [[Protocol]] in the same change? (Maintainer's call.)
- Can the conditional rule (`resolved` required exactly when `status: done`) be expressed in a tag schema, or does it need a separate check? (Evidence needed from the live schema mechanism.)
- Enforcement level: lint-only surfacing, or hard validation (`mustValidate`)? Decide before applying, since hard validation affects writes to non-conforming pages.
- Which existing todo pages currently violate the contract, and how are they remediated (fix in place vs grandfathered)?
