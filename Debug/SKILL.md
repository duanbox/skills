---
name: Debug
description: Diagnose concrete EndGods failures from live evidence and fix only when requested. Use when handling crashes, exceptions, Console errors, broken behavior, missing references, or failing tests.
---

# Debug

Build the feedback loop before changing the implementation. A diagnosis request is read-only; a request to fix or implement authorizes only the smallest root-cause change needed for the proven defect.

## Authority and live state

1. Follow the current project instructions. Use `Docs/INDEX.md` when the relevant owner is unclear.
2. Start from the failing command, artifact or behavior. For Unity Editor work, follow Docs/rules/unitymcp.md and use the installed plugin index for current APIs.
3. For Unity runtime or Scene issues, inspect the live Console, loaded Scene and relevant state, including inactive objects when needed. Verify the actual project, tool schema and inner results. Use the verified CLI first, then MCP for specialized workflows or confirmed gaps. A lookup miss alone cannot establish absence.
4. Use LastUnityError.txt only when live Unity evidence is unavailable or insufficient. Treat it as stale until corroborated.
5. Inspect recent changes and the closest working reference for the suspected failure.

## Root-cause loop

1. Reproduce or define the smallest reliable pass/fail signal.
2. Separate proven facts from assumptions.
3. Trace the bad value, state, reference, resource path, or lifecycle transition back to its source.
4. State one hypothesis and why the evidence supports it.
5. Test one variable at a time with the smallest safe probe.
6. If the hypothesis fails, return to evidence collection instead of stacking fixes.
7. When repeated hypotheses fail, reset the evidence model and reassess the execution path, authority, and architecture. Ask the user only when progress requires a material decision, missing authority, unavailable external state, or new scope; do not stop merely because a fixed attempt count was reached.

Do not use delays, retries, polling, swallowed exceptions, defensive defaults, or broad null checks to hide an unknown cause.

## Fix gate

When a fix is explicitly requested:

- Patch the narrowest source of truth.
- Preserve unrelated working-tree changes.
- Reuse existing services, registries, UXML/USS or Scene/Prefab ownership, and project tooling.
- Use GameLogger for durable diagnostics and remove temporary instrumentation before handoff.
- Do not introduce new dependencies or broad cleanup without approval.
- Do not use dotnet build as Unity compilation authority.

## Validation

For modified runtime C#:

1. Run Tools/venv/Scripts/python.exe Tools/lint/check_project_rules.py.
2. Follow the one-compile-request and recovery contract in AGENTS.md and Docs/rules/unitymcp.md: select one verified CLI or MCP transport, then read its terminal status; never trigger both.
3. Read current Console and report every non-expected error or warning. Fix only task-owned failures within the authorized scope.
4. Use the smallest relevant flow or focused test when behavior or serialized/runtime contracts changed; do not start TestRunner solely because code changed.
5. Capture the affected screen or state when UI is involved.

For data, assets, scenes, prefabs, or Naninovel changes, run the matching importer, reference, screenshot, or scenario validation required by AGENTS.md.

Report each result as Verified, Should work, or Skipped / blocked, with the exact evidence. Never claim the defect is fixed solely because code changed.
