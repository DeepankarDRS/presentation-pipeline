# scripts/ — what runs where (2026-11-26)

Run from `presentation-pipeline/` as `python -m scripts.<name>`. `scripts/legacy/` has its own README.

**Pipeline only:** `src/` is the pipeline. Test tooling inside it: `src.runner`, `src/utils/case_loader.py`, `src/utils/strict_schema.py`. Web-UI editing only: `outline_replanner`, `slide_replanner`, `slide_edit_service`, `theme_swap`.

- **Test PC** = needs `OPENAI_API_KEY` or PowerPoint. **Build PC** = free, LibreOffice at most. **Both** = either.
- **Stale** = sets `POM_BLOCKS`/`POM_NODES`, compares the old hand-drawn route with the code-drawn one, or is the phase0b composer. Their defaults (`tiles`, all nodes) are the live route; a script that overrides them tests a route the pipeline no longer ships.
- "Lib for" = a still-valid script imports it; deleting it breaks that script.

| Script | Runs on | Cost | Status | Note |
|---|---|---|---|---|
| bullet_gallery | build | free | stale | sets POM_NODES |
| card_gallery | build | free | stale | POM_BLOCKS=tiles |
| card_paid | test | paid | stale | both routes |
| card_plan_only | test | paid | valid | planning-only card plans |
| card_replay | build | free | stale | lib for planner_look |
| composition_convention | build | free | stale | POM_NODES |
| composition_gallery_left | build | free | stale | sets POM_NODES |
| composition_paid | test | paid | stale | both routes |
| composition_test | build | free | stale | POM_BLOCKS=tiles |
| eval_compare | both | free | valid | |
| eval_import | build | free | valid | LibreOffice render of an emailed bundle |
| eval_lineage | both | free | valid | |
| eval_metrics | both | free | valid | lib for eval_* |
| eval_run | test | paid | valid | `--fixtures` is free; `--nodes` and `--compose` options are stale |
| export_icon_names | build | free | valid | |
| from_plans | both | free | valid | lib (only node_test* use it) |
| gen_from_plans | test | paid | valid | |
| geometry_replay | build | free | valid | |
| kpi_gallery | build | free | stale | POM_BLOCKS=kpi |
| kpi_paid | test | paid | stale | both routes |
| kpi_plan_only | test | paid | valid | `--rescore` free |
| kpi_replay | build | free | stale | arm A vs B; lib for testpc_check |
| label_sizes | build | free | valid | |
| left_blocks_gallery | build | free | stale | POM_BLOCKS=tiles |
| make_gj_h1_case | build | free | valid | |
| node_break_map | build | free | valid | |
| node_break_map_blocks | build | free | stale | POM_BLOCKS=tiles route |
| node_replay | build | free | stale | sets POM_NODES |
| node_test | test | paid | stale | 1a nodes-vs-off arms, phase0b expand/fit |
| node_test_score | build | free | stale | 1a |
| node_test_select | build | free | stale | 1a |
| node_test_sheet | build | free | stale | 1a blind sheets |
| nodes_powerpoint | test | free | stale | PowerPoint, both routes |
| ownership_probe | build | free | stale | sets POM_BLOCKS |
| palette_contrast | both | free | valid | |
| phase0b/compose_deck, expand, fit, render, replay, measure.mjs | build | free | stale | phase0b composer |
| phase0b/fontcheck | build | free | valid | used by kpi_replay, node_test_score, syntax_audit |
| planner_ab | test | paid | valid | `score` free |
| planner_look | both | paid run; sheet/score free | valid | |
| planner_schema_compare | build | free | valid | |
| render_check | build | free | valid | |
| syntax_audit | build | free | stale | sets POM_BLOCKS/POM_NODES |
| testpc_check | test | free | valid | |
| theme_gallery | build | free | valid | |
| tile_combined | test | paid | stale | both routes |
| tile_gallery | build | free | stale | POM_BLOCKS=tiles |
| tile_replay | build | free | stale | POM_BLOCKS=kpi |
| tile_same_plan | test | paid | stale | both routes |
| tile_wide | build | free | stale | POM_BLOCKS=kpi |
| usage_report | both | free | valid | |
| variant_gallery | build | free | valid | |
| variety | both | free | stale | lib for 1a only |
