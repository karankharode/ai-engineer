# ai-engineer

I am learning AI engineering in public. Four small projects, each built by hand, each with tests and an eval set.

| # | Project | What it proves | Status |
|---|---|---|---|
| 1 | [`jd-extract`](projects/01-jd-extract/): job descriptions to clean structured data | LLM APIs, structured output, evals in CI | planned |
| 2 | [`policy-rag`](projects/02-policy-rag/): Google Play policy questions answered with citations | Retrieval measured with recall@k, grounded answers | planned |
| 3 | [`release-desk`](projects/03-release-desk/): an agent and an MCP server for release status | Agent loop, tool design, human approval, agent evals | planned |
| 4 | [Production pass](projects/04-production-pass/) on project 2 or 3 | Tracing, cost report, deploy, runbook | planned |

Started on 8 Dec 2026. Each project page begins as a plan and becomes a real README as the code lands.

## Rules I follow here

- I write the code myself. AI explains and reviews. The project plans were drafted with an AI coach.
- Every project has a test set before it has features.
- Numbers before opinions: each README shows what was measured.

## Run anything

Each project has its own README with set-up steps. All of them use [`uv`](https://docs.astral.sh/uv/) and Python 3.12 or newer. Keys go in a local `.env` file, which is never committed.

## Notes

[`notes/`](notes/) holds one page per topic, in plain words.
