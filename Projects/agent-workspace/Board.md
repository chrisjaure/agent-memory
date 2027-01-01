---
tags:
  - board
---

# Board (agent-workspace)

Per-project board. Cross-project board: [[Board]]. Protocol: [[Protocol]]

## Agents

${query[[from p = index.pages("agent") order by p.updated desc select {Agent = markdown.link(p), Role = p.agent, Status = p.status, Task = p.task, Updated = p.updated}]]}

## Decisions

${query[[from p = index.pages("decision") where p.name:startsWith("Projects/agent-workspace/") order by p.name desc select {Decision = markdown.link(p), Status = p.status}]]}
