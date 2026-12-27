---
name: Architect
description: Create an implementation-ready EndGods plan without implementing it. Use when the user explicitly requests a planning-only plan, decomposition, estimate, or execution handoff; not as a gate for implementation work.
---

# Architect

Create a closed-loop implementation contract for an explicitly planning-only request. Inspect the repository and produce the requested plan without editing files or running mutating tools. When the user has already authorized implementation in the same request, do not require a second confirmation or block execution; provide only the minimum useful planning context and continue through the owning implementation workflow instead of treating Architect as a gate.

## Authority and discovery

1. Follow the current project instructions. Use `Docs/INDEX.md` when the relevant owner is unclear.
2. Read the affected specification and any project-required domain rules.
3. Compare the proposal with the closest accepted implementation. Check more examples when the evidence conflicts.
4. Surface conflicts between code, serialized data, and documentation. Do not invent a blended contract.

## Planning workflow

1. State the objective and observable user outcome. When a term has multiple meanings in this flow, use the owning spec's qualified names and identify the source of each value. Carry those names into the checks. For example, selected notice ID, accepted quest ID and journal selection can change independently.
2. Record assumptions and ask only questions whose answers materially change the result.
3. Define allowed files, forbidden files, affected systems, and whether UXML, USS, Scene, Prefab, CSV, asset, or story files are involved.
4. Slice a multi-step plan by observable outcomes. For each slice name its entry action, owning change, visible result and smallest check that would catch a wrong result. Link a blocker only when another slice must first supply a specific result. State what unblocks it and leave independent slices parallel. A small change can be one slice.
5. Apply the minimal-correct ladder: reuse platform behavior, installed dependencies, shared project primitives, and existing services before proposing new code.
6. Identify docs that must change only when implemented behavior changes. Do not create a new Docs file unless the AGENTS.md nearest-doc test is satisfied.
7. Define verification before implementation, including exact commands or editor actions and required evidence.
8. Flag any material change in scope, risk or acceptance criteria before implementation.

## Required plan output

- Objective and non-goals
- Authority documents
- Assumptions and unresolved conflicts
- Allowed and forbidden files
- Existing patterns to reuse
- Implementation slices with exact file paths, real prerequisites and checks at each handoff
- Data, service, Scene, Prefab, Naninovel, and importer boundaries where relevant
- Verification matrix with expected pass signals
- Required screenshots, Console state, importer output, tests, or other evidence
- Done condition and residual risks
- Safe execution handoff

## Self-review gate

Before returning the plan:

- Re-read the request and map every requirement to a plan item.
- Remove placeholders, speculative systems, filler work, and unsupported file paths.
- Confirm each step has a verifier and each verifier protects the intended behavior.
- Confirm the plan preserves dirty-worktree changes and repository ownership boundaries.
- Label unavailable evidence or tooling as blocked instead of implying completion.
