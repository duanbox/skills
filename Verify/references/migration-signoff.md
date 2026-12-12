# Major Unity or package migration signoff

Use this gate only when the user asks whether a major Editor, engine, or package migration is complete or ready for continued development. Define the representative project flow and the expected warning/error baseline before testing. Collect fresh, separately attributable evidence for package resolution and import, Unity compilation and Editor Console, the applicable project rule scan and focused tests, a Player build and its report, and a continuous Player run through the representative main flow including save and Continue when those are in scope. Inspect the Player runtime log and exit log as separate evidence. Name branches, platforms, or paths that were not exercised. A segmented smoke run does not stand in for the continuous flow.

Unity Test Runner is single-owner. If a job is queued or running, poll it to terminal state before starting another.
