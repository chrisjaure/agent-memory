---
tags:
  - todo
status: done
opened: 2027-01-01
resolved: 2027-01-01
---

# Define task allocation claim discipline

## Problem

[[Protocol]] Page frontmatter says only "`in-progress` is the claim state": who claims and who resets an abandoned claim are unspecified, so concurrent root sessions cannot tell from the space alone whether a task is allocated or stale.

## Evidence

- [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]] deferred claim ownership: "Who holds the claim (owner field, keying, expiry) is not defined here". The follow-on task closed without settling it.
- Rendered [[Projects/agent-workspace/Todos]] on 2027-01-01: 9 open, 0 `in-progress`, 17 done, during active sessions.
- Root `AGENTS.md` points overlap checks at the Board, but Boards query `decision` pages only; tasks render on Todos.

## Decision

Signed off by maintainer 2027-01-01, with manual reset on abandonment (no timeout rule). Canonical text: [[Protocol]] Page frontmatter (`todo` bullet) and Amendments log entry, 2027-01-01. Companion edit applied to root `AGENTS.md` coordination bullet in the same change.
