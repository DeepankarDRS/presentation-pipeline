# scripts/legacy — finished one-off experiments

Moved here 2026-11-19: no live script, test or AGENTS.md command uses them. Their results live in `docs/eval/` / `docs/`.
They still run (`python -m scripts.legacy.<name>`), but nobody keeps them in step with the pipeline.
`phase0b_*.py` were `scripts/phase0b/*.py`.

| Script | What it did |
|---|---|
| `plan_only.py` | Test 1 planning-only runs + scoring (uses `src/legacy/planning`) |
| `timeline_plan_only.py` | timeline-node planner check (2026-11-02) |
| `bullet_census.py` | what the LLM wrote on lists, before the bullet node |
| `chart_gallery.py`, `chart_survey.py`, `chart_replay.py` | chart pass 2026-10-22 / chart node replay |
| `tile_hint_replay.py`, `tile_one.py`, `composition_replay.py` | tile / composition node experiments (Oct–Nov) |
| `palette_preview.py` | palette research 2026-10-06 |
| `native_style_probe.py` + `.mjs` | which style attributes POM takes per native node |
| `structure_loss.py`, `plan_flags_report.py` | planner fidelity reports |
| `verify_li_nesting.py`, `find_nul.py` | one bug each, fixed |
| `embed_fonts.py` | font embedding test (live code: `src/compiler/font_embed.py`) |
| `phase0b_check.py`, `phase0b_fontexp_replay.py`, `phase0b_pack_replay.py` | phase 0b checks / replays |
