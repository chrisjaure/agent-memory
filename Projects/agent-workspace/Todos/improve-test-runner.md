---
tags:
  - todo
id: f266b685-1f3e-4b25-8d93-e2644e459858
title: "Improve test runner/test suite"
status: done
opened: 2026-12-20
resolved: 2026-12-21
---

# Improve test runner/test suite

Motivation: slow and flaky runs; full runs are slow. The TypeScript files need a proper runner. Also add the suite to CI.

## Resolution

Shipped in PR #18 (`1822672`): the `check`/`check:full` interface, derived selection, AI-shaped output, and CI, with decisions in ADR-0010. Retired by `ca03cda`, which archived the research file per the graduation rule.

---

Imported from `TODO.md` git history on 2026-12-31 (entry removed when resolved).
