---
name: game-playtest
description: Design or analyze evidence-based human playtests for EndGods gameplay, narrative, onboarding, time actions, navigation, dungeons, combat, UI, or the D1-D10 demo. Use for protocols, observations, feedback analysis, or experience hypotheses; not for machine verification, simulated-player claims, debugging, or automatic tuning.
---

# Game Playtest

Use `PLAN`, `ANALYZE`, or `DELTA` mode. Do not edit the game, tune values, or convert feedback directly into backlog work.

## Evidence boundary

- Human playtest evidence requires a real participant. Agent navigation, automated tests, screenshots, and developer self-play must be labeled accurately and never presented as independent human proof.
- Record observation separately from interpretation and recommendation.
- Do not collect personal data, recordings, or telemetry beyond the participant's consent and the authorized study scope.

## Authority router

1. Identify the tested flow and read its governing contract. Use the project index to locate missing owners.
2. For demo studies, use the demo plan. Include time, narrative or other system rules when the hypothesis depends on them.
3. When a finding depends on machine verification, check the affected testing rule or matrix row. Route machine failures to `Verify` or `Debug` instead of relabeling them as playtest findings.
4. Use the tested build, commit, data, and starting save as evidence; do not assume the current editor state matches the participant's build.

Choose PLAN, ANALYZE or DELTA from the requested outcome. Read the matching [mode details](references/playtest-modes.md) before evaluating results.

## Guardrails

- Do not fabricate player quotes, reactions, timings, or sample sizes.
- Do not import generic D1/D7/D30 retention, NPS, session-length, monetization, gacha, or live-operations thresholds.
- Do not infer a system need merely because a player had idle time.
- Do not change balance, content, UI, or story without a separate implementation request.

## Output

- Mode, hypothesis, build identity, participant and environment
- `PLAN`: protocol, observation schema, intervention rules, and predefined verdict rule; findings are not required before sessions occur
- `ANALYZE` or `DELTA`: evidence log and findings with observation, interpretation, severity, confidence, and evidence reference
- Verdict and limitations
- Minimal next experiment or owning handoff

## Method provenance

This workflow adapts focused hypothesis, observation, and report practices from the MIT-licensed [gstack-game playtest skill](https://github.com/fagemx/gstack-game/blob/main/skills/playtest/SKILL.md) and Donchitos' [playtest-report](https://github.com/Donchitos/Claude-Code-Game-Studios/blob/main/.claude/skills/playtest-report/SKILL.md). Retention, monetization, recruitment-budget, and generic studio-path assumptions are excluded.
