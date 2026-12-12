---
name: art-pipeline
description: Route EndGods bitmap creation, redraw, provenance, promotion, and visual QA. Use when working on character art, CGs, backgrounds, UI bitmaps, icons, map art, or VFX textures.
---

# EndGods Art Pipeline

Use this skill as a thin project router. Do not duplicate model guides, character lore, or prompt libraries here.

## Route by asset and stage

1. Apply the current request and AGENTS.md.
2. Use the relevant channel, processing and provenance rules in `Docs/rules/rules_assets.md`.
3. For creation or redraw, check the approved brief and `Docs/rules/art_style_summary.md`.
4. Before promotion to `Assets/Game/...`, use `Docs/sop/ai_asset_promotion.md`.
5. For world-map assets, select the relevant `Docs/rules/rules_map.md`, `Docs/systemspec/map_locations_design.md` or `Docs/sop/map_node_workflow.md`. For town or dungeon backgrounds check the corresponding authority.
6. For UI assets, follow the requested stage in `Docs/Pipeline/ui-vibe-coding-pipeline.md` and the affected brief.

When documents conflict, follow the more specific current project rule and surface the conflict.

## Work in scope

Check the existing inventory and replacement authorization before creating art. Use the [relevant workflow section](references/asset-workflow.md) for redraw versus local edits, reference roles, processing, provenance, promotion or failed iterations. Use built-in imagegen, keep originals in `ai/...`, and preserve approved assets and GUIDs. No silent backend switch or procedural substitute. Confirm [bitmap QA](references/bitmap-qa.md) before promotion.

## Done condition

Report the generated and promoted files, provenance location, visual QA evidence, Unity or screenshot validation when required, cleanup result, and any skipped check.

Separate source/candidate QA, Unity importer/reference checks, and final in-game screenshot evidence. If final in-game visual proof is required but missing, report `Skipped / blocked` with the exact blocker; do not report the asset done from a prompt, candidate image, source PNG, isolated crop, successful conversion, GUID preservation, or Console-only evidence.
