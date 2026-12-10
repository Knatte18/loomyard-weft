# Check ranks 3 and 9 of the setup-context study in one launch

`setup-context-cu-followup-303c9b` · Note · enhancement, claude, shuttle

The setup-context-cuts run (commit 7606aaea2) left out rank 3 (a permissions.deny entry such as Agent(Explore) per unused agent type) and rank 9 (includeGitInstructions false in a run session's settings) because no run session could start a Claude session to check that each mechanism works. The run's settings document carries neither, and the study's outcome names both as waiting on one launch. Make one launch with both settings and read whether the agent listing still names the denied types and whether the git status block is still there. Then make each cut whose mechanism works, as docs/research/tokens/setup-context-2026-12-09/report.md section 6 ranks them.
