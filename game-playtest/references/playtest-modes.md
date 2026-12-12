# Human playtest modes

## PLAN mode

1. Define one falsifiable player-experience hypothesis.
2. Record participant profile, first-time or returning status, sample source, build or commit, platform, input method, starting state, route, stop condition, and known contaminating issues.
3. Select only observations that can test the hypothesis: time to orient, decisions, pauses, backtracking, misclicks, help requests, exits, retries, choice comprehension, or time-cost misunderstanding.
4. Write neutral tasks and non-leading follow-up questions. Do not teach the intended solution while testing comprehension.
5. Define the verdict rule before the session and state what one session cannot establish.

## ANALYZE mode

1. Normalize notes into timestamped observations and retain direct evidence references.
2. Record every moderator intervention because it changes the result.
3. Classify findings as bug, comprehension, navigation, interaction, narrative, design, content, balance, performance, or unknown.
4. Evaluate frequency, severity, representativeness, competing explanations, and confidence without inventing statistical significance.
5. Return `SUPPORTED`, `MIXED`, `NOT_SUPPORTED`, or `INCONCLUSIVE` for the hypothesis.
6. Recommend the smallest next experiment or owning diagnostic task; do not prescribe a broad redesign from one opinion.

## DELTA mode

Compare two explicitly identified builds under equivalent starting conditions. Report changed observations, unchanged problems, new regressions, confounders, and whether the original hypothesis moved. Do not compare memory of an old session with instrumented evidence from a new one as if the data quality were equal.
