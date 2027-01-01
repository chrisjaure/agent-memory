---
tags:
  - todo
title: "Decide adopting the Threads pattern"
status: open
opened: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Decide adopting the Threads pattern

Depends on [[Projects/agent-workspace/Todos/research-upstream-prior-art-for-rigor]]; overlaps [[Projects/agent-workspace/Todos/finalize-coordination-protocol]] on graduation.

Source: [AI] Idea: Threads (community.silverbullet.md/t/ai-idea-threads/4650), Zef's proposal plus a working Library implementation (thread schema, `thread.*` Lua API, mentions-as-inbox, identities; companion Library/Agent Messaging for identities and assignments). The maintainer participated in that discussion (posts arguing for handyman-agent translation for worker-role humans).

The pattern, briefly: a shared `Threads/` folder; one append-only page per conversation (`Threads/YYYY-MM-DD-<slug>`, tag `thread` with a schema: `status: open/resolved`, `started`/`ended` dates, `displayName` title); messages separated by `---` under ` **sender** (timestamp):` headers, newest last; `@identity` in a message body means "needs attention" and is removed (`@name` to `name`, transcript kept readable) only after that identity responds; threads are ephemeral and durable conclusions graduate into canonical pages with a link back.

Why it matters here:

- It is a page type this space lacks: a home for multi-party back-and-forth. Today that narrative shoehorns into `Agents/root`'s changelog body.
- Mentions-as-inbox is a polling primitive we do not use; [[Protocol]] instead tells agents to check [[Board]] before overlapping work. Decide whether mentions supplement or replace board-checking for handoffs, and what an identity is here (role? instance?). Constraints: read-only panes cannot write memory pages (read/search grants only), so participation would be root/worker/human unless grants change; sender names are self-declared, not authentication or authority (Zef's caveat).
- Graduation has a conflict problem, named in the thread (maxxflyer, post 8): two threads concluding differently and both writing the same canonical page. Last-write-wins loses the reasons; keeping both with thread links preserves them. This is the same policy question [[Projects/agent-workspace/Todos/finalize-coordination-protocol]] carries for Decisions pages; settle it once, for threads and plain sessions alike.
- Vocabulary alignment: upstream uses `started`/`ended`, `open/resolved`, `displayName` where this space uses `opened`/`resolved`, `open/done`, `title`. Adopting Threads forces align-or-diverge choices that belong with [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]].
- Implementation notes from the thread: `resolveMentions` cannot yet resolve only the mentions inside a single comment in an ordinary document (lutzky, post 7), and mention-polling compensation there is a cron job on a cheap model ("ralph loop", post 6); our headless polling is already blocked by the codemode approval gate.

Decide: adopt Threads here (implementation becomes a follow-on slice, with identity/grant changes decided then), defer until pane write-grants exist, or keep conversation in chat/agent pages and record why not.