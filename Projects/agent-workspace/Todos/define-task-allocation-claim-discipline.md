---
tags:
  - todo
status: open
opened: 2027-01-01
---

# Define task allocation claim discipline

## Problem

[[Protocol]] Page frontmatter says only "`in-progress` is the claim state": who claims and who resets an abandoned claim are unspecified, so concurrent root sessions cannot tell from the space alone whether a task is allocated or stale.

## Evidence

- [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]] deferred claim ownership: "Who holds the claim (owner field, keying, expiry) is not defined here". The follow-on task closed without settling it.
- Rendered [[Projects/agent-workspace/Todos]] on 2027-01-01: 9 open, 0 `in-progress`, 17 done, during active sessions.
- Root `AGENTS.md` points overlap checks at the Board, but Boards query `decision` pages only; tasks render on Todos.

## Open questions

- Maintainer: manual reset on abandonment (proposed below), or a timeout rule?

## Proposal

Replace the tail of the `todo` bullet in [[Protocol]] Page frontmatter:

> `in-progress` is the claim state, set on allocation by root or maintainer and reset to `open` on abandonment by the claimer or maintainer; it is not a lock or lease.

Companion edit in root `AGENTS.md`, same change after signoff:

> When the server is up, before overlapping delegated work read rendered `Projects/agent-workspace/Todos` and candidate task pages (Boards list decisions), set `in-progress` on claimed pages, and give workers disjoint file scopes; when down, note and proceed.
