
# Research

Research for this project lives here, not in the repo: pages are tagged `research`, `status: open` while live and `status: archived` (with a `resolved` date) once closed. Durable decisions still graduate to repo records (ADRs) per [[Protocol]].

${query[[from p = index.pages("research") order by p.name desc select {Page = markdown.link(p), Status = p.status, Started = p.started}]]}

