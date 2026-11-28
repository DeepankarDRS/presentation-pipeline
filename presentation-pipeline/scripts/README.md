# scripts/ — what runs where (2026-11-28)

Run from `presentation-pipeline/` as `python -m scripts.<name>`. The stale experiment scripts (route comparisons,
`POM_BLOCKS`/`POM_NODES` overrides, the phase0b composer, the 1a node test) and `scripts/legacy/` were deleted on
2026-11-28; they are kept on branch `archive/experiments-2026-11`.

**Pipeline only:** `src/` is the pipeline. Test tooling inside it: `src.runner`, `src/utils/case_loader.py`, `src/utils/strict_schema.py`. Web-UI editing only: `outline_replanner`, `slide_replanner`, `slide_edit_service`, `theme_swap`.

**Test PC** = needs `OPENAI_API_KEY` or PowerPoint. **Build PC** = free, LibreOffice at most. **Both** = either.

| Script | Runs on | Cost | Note |
|---|---|---|---|
| card_plan_only | test | paid | planning-only card plans |
| critic_check | test | free; `--paid` one deck | critic-auto loop check; screenshots need PowerPoint |
| eval_compare | both | free | |
| eval_import | build | free | LibreOffice render of an emailed bundle |
| eval_lineage | both | free | |
| eval_metrics | both | free | lib for eval_* |
| eval_run | test | paid | `--fixtures` is free |
| export_icon_names | build | free | |
| from_plans | both | free | lib: load a saved run's plans |
| gen_from_plans | test | paid | |
| geometry_replay | build | free | |
| kpi_plan_only | test | paid | `--rescore` free |
| label_sizes | build | free | |
| make_gj_h1_case | build | free | |
| node_break_map | build | free | |
| node_break_map_blocks | build | free | lib for node_break_map (table / KPI / cards) |
| palette_contrast | both | free | |
| planner_ab | test | paid | `score` free |
| planner_look | both | paid run; sheet / score free | |
| planner_schema_compare | build | free | |
| render_check | build | free | |
| testpc_check | test | free | |
| theme_gallery | build | free | |
| usage_report | both | free | |
| variant_gallery | build | free | |
