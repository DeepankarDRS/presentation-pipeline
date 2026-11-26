# src/legacy — kept, not used by the pipeline

Nothing under `src/graph.py`, `src/api.py` or `src/runner.py` imports this folder.

| Path | What it was | Why it is here |
|---|---|---|
| `planning/` | Test 1 planning path (storyline + slide designer, 2026-09-27) | Not taken to production (AGENTS.md, user 2026-09-27). Its fidelity checks were ported into `src/agents/plan_checks.py` / `plan_ledger.py`. Prompts: `src/prompts/legacy/`. Runner: `python -m scripts.legacy.plan_only`. Tests: `pytest tests/legacy`. |

Moved here 2026-11-19 (dead-code cleanup). Deleted outright in the same pass (git history has them):
`src/agents/questionnaire.py` (5 fixed CLI questions; the elicitor replaced it),
`src/knowledge/core/golden-examples.yaml` (off since 2026-10-08 behind `POM_EXAMPLES=on`),
`src/node/compile-pom.txt`, `src/node/package.txt` (stale copies of `compile-pom.js` / `package.json`).
