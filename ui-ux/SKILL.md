---
name: ui-ux
description: Implement or verify an approved EndGods screen in UI Toolkit when changing UXML, USS, binding, navigation, input or a visible state. Follow the existing owner for a remaining uGUI screen. Skip for FAST value tweaks.
---

# EndGods UI implementation

Use the requested stage in `Docs/Pipeline/ui-vibe-coding-pipeline.md` §0. Locate the screen and shared controls in `Docs/Knowledge/uitk_component_catalog.md`. An approved image, .pen, brief or existing screen defines the target. Reuse prior decisions. For unresolved design, see `game-ui-designer` and the [agreed reference method](../game-ui-designer/references/art-direction-and-references.md).

- **UI Toolkit** — UXML owns structure and templates, USS owns appearance and layout. Keep page geometry local. Check stylesheet order, selectors, names, view-data keys and affected consumers. Scene/Prefab owns the host, panel settings and references. C# binds data and state, handles input and animation, and releases callbacks on unbind or detach. Reuse the existing list or pool. Avoid runtime reconstruction or layout repair.
- **Content and controls** — Preserve real content density, focus, actions and exits. Follow `Docs/Knowledge/fonts.md` at display size and use UIDataAsset for runtime colors. Keep approved bitmaps and shared primitives. Route new art through `Docs/rules/rules_assets.md`. Only existing uGUI flows use their authored geometry and TMP until replacement is authorized and verified. [Legacy and UX notes](references/unity-ui-ux.md) are optional.
- **Interrupted input** — When a selection, transition or delayed binding can be interrupted, issue the next valid action before the previous update settles. For affected lifecycles, close and reopen with work pending. Follow §10.2 to compare selection, displayed content and focus after pending work resolves. Respect the panel's reset or retention rule.
- **Proof** — Follow pipeline §10.2 and AGENTS.md §9. Compare the same state and region in real GameView at matching scale. Fix visible blur, clipping and overflow. Exercise changed input and bindings, including reuse and exit where relevant. Report evidence and gaps. A trial needs no finalization paperwork.

Use installed Unity guidance or official documentation for API questions and `Docs/rules/unitymcp.md` for Editor access. Keep package installation and framework changes within authorization.
