# Agentic Memory Graph Engine

A graph-based memory layer for agent systems, capturing events,
decisions, entities, and relationships with explainable queries.

<!-- current-status:start -->
## Current status

Last update applied: 2026-12-27.

**Changed in this update**

- Updated `.gitignore`.

**Checked**

- On macOS: 1 test passes.
- `python -m amg.cli ingest --events examples/meeting.json --out out` runs without errors.
<!-- current-status:end -->

## Quickstart

```bash
python -m venv .venv
source .venv/bin/activate
python -m amg.cli ingest --events examples/meeting.json --out out
python -m amg.cli explain --graph out/graph.json --node decision-1
```

Outputs: `out/graph.json` and `out/graph.dot`; `explain` prints a simple summary for the chosen node.
