# agent-workspace in SilverBullet

Shared board for this repo: decisions and task status are recorded here through MCP, and the pages below render that state live. Nothing here is a personal note.

## Start here

- [[Board]]: every recorded decision, as a table.
- [[Protocol]]: how work is recorded here: proposals, decisions, completion.
- [[Projects/agent-workspace/Research]]: working research drafts and evidence for this surface.
- [[Projects/agent-workspace/Todos]]: open and completed tasks; status lives here, no commit needed to change it.

## Recent decisions

${query[[from p = index.pages("decision") order by p.name desc limit 5 select {Decision = markdown.link(p), Status = p.status}]]}

## About this space

- Repo-local instance of the shared coordination space (every project under `Projects/<project>/`; see [[Protocol]] Scope): own container, own data, bound to 127.0.0.1:3001, managed by `mise run silverbullet` (`surfaces/silverbullet/silverbullet.sh`).
- Durable decisions get a page under `Projects/<project>/Decisions/`. See [[Protocol]].

