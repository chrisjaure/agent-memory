---
tags:
  - todo
title: "Default `git diff` pager doesn't work with `bench diff`"
status: done
opened: 2026-11-28
resolved: 2026-12-09
---

# Default `git diff` pager doesn't work with `bench diff`

`git diff` exits when the diff is small, so opening it in a Zellij pane just closes right away because it uses `--close-on-exit`. Perhaps I should not rely on the configured `git diff` pager. The workspace pager also does not travel to other directories because it's locally configured. Need to find a way to set a sensible, self-contained default that can be overridden easily by the user.

## Resolution

Resolved by `a08b484` ("portability improvements (#1)"): bench diff owns its pager instead of inheriting the repository's. Retired by `3e620ad`. Pre-UUID entry (numbered list item), so no `id`.

---

Imported from `TODO.md` git history on 2026-12-31 (entry removed when resolved).
