---
name: Verify
description: Verify EndGods changes with fresh, risk-based evidence. Use when checking lint, Unity compilation and Console, tests, importers, screenshots, acceptance, or completion claims.
---

# Verify

Evidence precedes every PASS claim. Verification may run the checks authorized by the request, but it does not edit implementation files or silently fix failures.

## Select the evidence

Match the actual diff to AGENTS.md §9. Keep FAST checks local. For tests or test lifecycle, use the relevant part of Docs/rules/rules_testing.md and any applicable acceptance contract. For Editor access, use Docs/rules/unitymcp.md. Consult Docs/INDEX.md only to locate an unclear owner.

## Core gates

Use the applicable gates, not a generic build ritual:

- Project rules: Tools/venv/Scripts/python.exe Tools/lint/check_project_rules.py
- Documentation-only work: run only the applicable text, encoding, link, index, or focused rule checks; do not invoke Unity solely for documentation.
- For visual changes, follow AGENTS.md §9 and Docs/rules/rules_testing.md §3. For UXML, USS or other visible edits check imports and Console. Compare the affected state in real GameView at the target scale and inspect 100% details for blur, clipping and overflow. Exercise changed behavior separately. For serialized Scene/Prefab edits include the rule scan, narrow diff and saved references. Persistent EndGods.unity writes require the read-only TMP/Scene safety audit. Visual edits alone do not trigger C# recompilation or TestRunner.
- Compile-relevant C#: follow AGENTS.md and Docs/rules/unitymcp.md; verify stable Edit Mode, submit one compile through the selected CLI or MCP transport, inspect the inner result and terminal status, then read Console. Do not trigger both transports or resubmit after a timeout without checking whether it started.
- Behavior or non-FAST serialized contracts: smallest intent-protecting flow or focused test; code changes alone do not require TestRunner
- PlayMode tests: detached mode as required by Docs/rules/unitymcp.md
- Runtime UI: focused PlayMode or flow evidence plus required screenshot. For interruptible changes, follow `Docs/Pipeline/ui-vibe-coding-pipeline.md` §10.2. Verify that a late callback cannot undo the last accepted action. Check focus against the screen's own navigation rules.
- Data: Unified Data Importer, headers, generated assets, dependent load paths, and Console
- Story: Naninovel import, identifiers, variables, commands, focused flow when runtime behavior changed
- Low-risk mechanical changes: use the replacement checks required by AGENTS.md and report the permitted test skip explicitly; recompile only when the changed file type or risk requires it

For major Unity or package migration signoff, apply the [migration gate](references/migration-signoff.md).

## Truth rules

- Do not use dotnet build as Unity compilation authority or as a substitute for Unity Console.
- Do not infer full success from a partial test, lint pass, prompt generation, previous run, or another agent's claim.
- Read complete outputs, exit codes, failure counts, screenshots, and Console state.
- Reuse checks tied to the same relevant revision, inputs, environment and state. Rerun affected checks after drift or whenever the acceptance contract requires fresh evidence.
- A test must protect intent and should fail when the protected rule is broken. For a multi-step handoff, use the owning terms and compare the producer's result with the consumer's actual state. If a panel opens on the wrong quest, the handoff failed even when the quest was accepted. Mark dependent outcomes unverified when their prerequisite is missing.
- Do not mark missing tools or screenshots as PASS.
- For a migration signoff, a compile, test, build, or single-event PASS proves only its own gate. If a later continuous run exposes a blocker, revise the earlier overall readiness claim and report the blocker before claiming the migration complete.
- Keep runtime Console findings, build report findings, and exit-log hints distinct. Label a confirmed stale or unrelated log entry as residual only with its source and time; do not count it as a current runtime warning or silently discard it.
- After a package upgrade, record observed API or command drift in the migration result. Propose a central skill change only after the affected flow has been verified and the source edit is authorized.

## Failure handling

If verification fails, report the first actionable failure and its evidence. A request to verify remains read-only. If the user explicitly requested a fix, follow Debug for the smallest root-cause change and then rerun this verification contract.

## Output

For every required gate, report:

- Command or editor action
- Result: PASS, FAIL, BLOCKED, or SKIPPED
- Exact evidence
- Scope protected
- Skip reason and residual risk

Conclude with Verified, Should work, or Skipped / blocked. Claim completion only when every required gate has fresh passing evidence.

For a major Unity or package migration, state the highest level actually supported: `Compile clean`, `Editor clean`, `Build clean`, `Player flow clean`, or `Migration ready`. The levels are cumulative; `Migration ready` requires every applicable gate in the migration reference to pass and an explicit list of untested scope or residual findings. Do not use a lower level as shorthand for full migration completion.
