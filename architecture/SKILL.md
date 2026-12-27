---
name: architecture
description: Apply EndGods architecture rules. Use when changing a C# module or dependency boundary, service or initialization ownership, data source of truth, or cross-system contract; not for work contained within an existing boundary.
---

# Architecture & Code Structure

Use this skill as a router and execution guardrail. Do not treat distributed skill text as a second copy of the repository architecture.

## Authority Order

1. Follow the current project instructions. Use `Docs/INDEX.md` when the relevant owner is unclear.
2. Read only the routed authority documents for the task:
   - code ownership, namespaces, dependencies: `Docs/rules/rules_code_structure.md`
   - folders and asset placement: `Docs/rules/rules_structure.md`
   - approved libraries and coding rules: `Docs/rules/rules_tech_stack.md`
   - resource-loading decisions: `Docs/rules/rules_resources.md`
   - UI architecture: `Docs/rules/rules_ui.md` and `Docs/Pipeline/ui-vibe-coding-pipeline.md`
   - testing and acceptance: `Docs/rules/rules_testing.md` and `Docs/rules/rules_test_acceptance_matrix.md`
   - domain behavior: the matching file under `Docs/systemspec/`
3. Check the closest implementation and the consumers of the affected contract.
4. When docs, code, Scene/Prefab data, or serialized data disagree, surface the conflict and follow the most specific authority. Do not average them into a new architecture.

## Workflow

1. Classify the material boundary change: module ownership, dependency direction, service registration or resolution, initialization owner, data source of truth, or cross-system contract. When two systems use the same word for different values, trace each qualified term to its existing identifier, writer and reader. Reuse the names from the owning spec. Distinguish a notice selection from a quest transition, for example.
2. Define scope and the pass/fail signal proportionally to the current AGENTS.md lane. Cross-system or delegated work alone does not enable Tools/ai_eval, receipts, or a full harness; use those only when explicitly requested or required by the owning complex/high-risk/release/independent-QA contract.
3. Walk the minimal-correct ladder: reuse the platform, installed dependency, existing service/interface, or current project pattern before adding code.
4. Keep dependencies explicit. Resolve `ServiceLocator` only at registration, bootstrap, `*Dependencies.cs`, initialization, or test-composition boundaries; cache or inject dependencies for runtime business methods.
5. Keep gameplay state and rules in C# system layers. Keep UI, animation, Naninovel, and VFX as presentation or orchestration layers.
6. Preserve UXML/USS, Scene/Prefab and serialized-data authority where the subsystem requires it. Do not add runtime normalization to conceal broken authoring data.
7. For multi-step work, group changes by observable paths through the affected layers. Check that the consumer sees the intended result before relying on it in a dependent slice. Flag material changes to approved scope or risk.

## Root-Cause Guardrail

For bugs, establish the observable failure before changing architecture. Capture the actual state transition, trace the real execution path, fix the smallest proven cause, and remove temporary diagnostics. Delays, cache/restore layers, polling, or defensive fallbacks are not fixes unless the evidence proves they are part of the contract.

## Verification

- Apply AGENTS.md §9 to the changed artifacts. Include the project rule scan for code, data, contract and checker changes.
- For Unity API/tool mechanics, use the relevant installed official Unity skill and Docs/rules/unitymcp.md. Compile-relevant C# gets one compile request through the selected verified CLI or MCP transport, terminal status, and Console; do not trigger both.
- Use the smallest intent-protecting flow or focused test when behavior, serialization, services, async timing, resources, or scene flow changes; TestRunner is not automatic.
- For low-risk mechanical changes, report `Skipped / low-risk mechanical change` and name the replacement checks.
- Report each result as `Verified`, `Should work`, or `Skipped / blocked`; do not call incomplete evidence done.

## Output

State the selected authority, architecture decision, touched boundary, verification evidence, and any unresolved conflict. Do not create a new architecture document when an existing authority document can absorb the decision.
