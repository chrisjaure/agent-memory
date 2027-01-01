---
tags:
  - todo
title: "`bench` commands are not portable"
status: done
opened: 2026-11-28
resolved: 2026-12-09
---

# `bench` commands are not portable

`bench` commands work only in the workspace directory with a `mise` install. Need to figure out how to use the workspace dependencies in any directory. I want to avoid a global install, but right now the temporary workaround I've used is `mise use -g <dep>`. Without it, I get an error from `mise` that a global version isn't set.

## Resolution

Resolved by `a08b484` ("portability improvements (#1)"): bench activates tools from any directory with an explicit provider. Retired by `3e620ad`. Pre-UUID entry (numbered list item), so no `id`.

---

Imported from `TODO.md` git history on 2026-12-31 (entry removed when resolved).
