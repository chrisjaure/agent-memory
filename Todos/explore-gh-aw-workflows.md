---
tags:
  - todo
id: 66a9f309-6826-49e2-b68e-9f3079e243bc
title: "Explore gh aw for a workflows primitive"
status: open
opened: 2026-12-20
---

# Explore gh aw for a workflows primitive

Experimental. Explore `gh aw` to add another primitive later: workflows. First workflow would be dependency bumps, with the Pi agent engine driving it. More details need exploration, including whether gh aw can drive Pi as its engine. Ref: https://github.github.com/gh-aw/

Research done 2026-12-20: [outcomes](docs/research/gh-aw-research.md), [process and pitfalls](docs/research/gh-aw-research-process.md). Pi is a built-in gh aw engine, but the workspace's `opencode-go/...` models have no sandboxed credential route (compile-verified rejection); a credential route (Copilot, direct API key, or the documented OpenRouter recipe) is the open decision. The process artifact specified a researcher subagent (tools, method, effort needs); it has since shipped (`agents/researcher/AGENT.md`) under the temporary turn cap (TODO `996319e6`).

---

Imported verbatim from `TODO.md` on 2026-12-31. Repo-relative links in the body refer to the agent-workspace repo, not this space.
