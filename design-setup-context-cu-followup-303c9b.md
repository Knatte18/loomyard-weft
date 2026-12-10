# Check ranks 3 and 9 of the setup-context study in one launch

`setup-context-cu-followup-303c9b` · Note · enhancement, claude, shuttle

The setup-context-cuts run left out rank 3 (a permissions.deny entry such as Agent(Explore) per unused agent type) and rank 9 (includeGitInstructions false in a run session's settings) because no run session could start a Claude session to check that each mechanism works. Make one launch with both settings and read whether the agent listing still names the denied types and whether the git status block is still there. Then make each cut whose mechanism works, as docs/research/tokens/setup-context-2026-12-09/report.md section 6 ranks them.

The arbiter of run setup-context-cuts left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Revert rank 9 as the review's option (b) says. Remove the IncludeGitInstructions field and its comment from settingsDoc in internal/shuttleengine/claudeengine/settings.go, the doc.go paragraph, and the key from testdata/settings-golden.json, and drop any test line that still asserts it. Then name rank 9 beside rank 3 as waiting on one launch, in _lym/landing/summary.md and in the outcome of docs/research/tokens/setup-context-2026-12-09/report.md and docs/research/README.md. The entry forbids relying on an unchecked mechanism, and no run agent can make the launch.
