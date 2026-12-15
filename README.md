# Wry — code-change impact agent

**Status: early working prototype.** Built by Aman Rane (Mumbai) for the
WeMakeDevs Graph Hacks hackathon. No external capital raised, no production
users yet — this repository is the prototype as built, published so the work
can be read, run, and criticised.

Wry answers one question for a developer about to merge a change: *what else
might this break, and which tests should run first?* It stores a codebase's
import structure as a graph (FalkorDB), traces multi-hop dependencies outward
from a changed file, and ranks the affected tests by importance.

## What it does (verified in the code)

- **Blast-radius tracing** — traverses `IMPORTS` paths up to 5 hops from a
  changed module and finds the tests that cover the impacted surface
  (`trace_change_impact` in `graph_agent.py`).
- **Test ranking** — FalkorDB `algo.pageRank` over the import graph orders
  recommended tests by the importance of the modules they cover, riskiest
  first (`rank_tests_by_pagerank`).
- **Architecture signals** — betweenness centrality finds bridge modules
  (choke points), label propagation (CDLP) groups the blast radius into
  architectural communities, and shortest-path shows the exact dependency
  chain between two modules.
- **MCP tools** — the graph operations are exposed as Model Context Protocol
  tools (7 read-only investigation tools, 1 write tool). The write tool,
  `create_test_plan_tool`, only persists a test plan after explicit human
  approval via a single-use token; the agent loop can propose a plan but
  never execute the write itself.
- **Agent loop** — `POST /api/agent/run` chains tools (trace → rank →
  communities → recall) in a bounded loop (max 5 steps), narrating each
  decision and showing the exact Cypher queries executed, with timings.
- **Graph-native memory** — investigations are recorded as `Investigation`
  nodes and recalled in later sessions.
- **Evaluation endpoint** — `GET /api/agent/evaluate` scores live traversal
  results against expected importers/tests for the synthetic demo graph,
  including an unknown-target rejection case.
- **Privacy-gated local indexing (off by default)** — optionally indexes a
  local Python repository's *metadata only* (relative paths, import/test
  edges; never source contents) after explicit operator opt-in. Intended
  only for public or otherwise non-restricted repositories.

Tool selection is rule-based and local by default. Optional
OpenAI-compatible model tool-calling can be enabled in `.env`; the model
chooses from a read-only allowlist and never writes Cypher.

## Demo data

The built-in demo graph ("Northstar Commerce") is **synthetic**: 8 modules,
7 tests, hand-built edges, seeded at startup. It exists so the prototype can
be run and evaluated without anyone's real codebase. Wry does not modify
source code and does not execute tests.

## Run locally

Requires Python 3.11+ and a FalkorDB instance (Cloud, or local Docker).

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in your FalkorDB connection details
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000>. The MCP endpoint is at
<http://127.0.0.1:8000/mcp/>.

Local FalkorDB via Docker:

```sh
docker run -d --name wry-falkordb -p 127.0.0.1:6379:6379 falkordb/falkordb:latest
```

Then set `FALKORDB_HOST=127.0.0.1`, `FALKORDB_SSL=false`, clear
username/password, and set `FALKORDB_ALLOW_NO_AUTH=true` in `.env`
(loopback-only; never use no-auth on an exposed service). Keep `.env`
private — it is git-ignored.

## Tests

```sh
python -m unittest discover -s tests -v
```

62 unit tests (`tests/test_graph_agent.py`) run against a fake graph and
need no FalkorDB credentials. A live smoke test needs your own instance.

## Layout

| Path | What |
|---|---|
| `main.py` | FastAPI app: UI, REST API, agent loop, MCP endpoint host |
| `graph_agent.py` | FalkorDB connection, demo seeding, local indexer, Cypher, MCP tools |
| `static/` | Single-page web interface |
| `tests/` | Unit tests (fake graph) |
| `docs/` | Demo script, research notes, submission checklist |

## Limitations (honest list)

- Demo graph is synthetic and small; real repositories are larger and
  messier. Traversal is capped at 5 hops, shortest-path at 10.
- Signals are structural (import edges), not semantic — a bridge module is
  architecturally central, not necessarily the riskiest change.
- Python-only local indexing; module-level edges only.
- CDLP community ids are non-deterministic across runs (grouping is stable,
  labels are not).
- No adoption, benchmarks on real codebases, or production deployment yet.

## Roadmap

- Index a real public repository end-to-end and publish the results
  (including where the ranking is wrong).
- Git-diff input: point Wry at a pull request instead of a file path.
- More languages for the local indexer; symbol-level edges.
- CI integration so the ranked test list can gate a merge.

## AI assistance disclosure

AI coding assistance (Muse, Meta's personal AI agent) was used at the
maintainer's request for code review and for implementing specified
improvements during the hackathon; design decisions, scope, and
verification were the maintainer's. Details are in the project history.

## License

MIT — see `LICENSE`.
