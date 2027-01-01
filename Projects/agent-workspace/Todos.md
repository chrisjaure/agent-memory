---
tags:
  - todo-index
---

# Todos

Open task list for this repo. Status lives here, not in git: flipping status is a page edit; when done, flip `status` to `done`, add a `resolved` date, and keep the page (see [[Protocol]]). Bodies are human-written; pages are referenced by path, so references stay unambiguous after other tasks are resolved.

## Overview

${todoChart()}

## In progress

${todoGroupedList("in-progress")}

## Open

${todoGroupedList("open")}

## Done

Seeded from `TODO.md` git history (entries removed from that file when resolved); pages are retained here as the record.

${todoGroupedList("done")}
