
# Board (agent-workspace)

Per-project board. Cross-project board: [[Board]]. Protocol: [[Protocol]]

## Decisions

${query[[from p = index.pages("decision") where p.name:startsWith("Projects/agent-workspace/") order by p.name desc select {Decision = markdown.link(p), Status = p.status}]]}


