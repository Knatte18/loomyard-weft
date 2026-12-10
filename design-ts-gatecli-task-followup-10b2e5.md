# Re-measure gatecli task-gate tier1 at a quiet load

`ts-gatecli-task-followup-10b2e5` · Task · enhancement, gate, testkit · starting · Worktree-Create

The run ts-gatecli-task-gate built ranks 1 and 4 (in part) of docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md. Its after calls measured internal/gatecli's task-gate tier1 at 23.8 s alone and 26.6 s beside a tier2 run, at a load of 28 to 31, which is above the 20 s target. The study's estimate of about 12 s was taken at a load of 23. After landing, take two tier1 calls with --gate naming a task key, on the package alone, at a quieter load, with the gate status read before each call. If the package is still above 20 s, pick a further cut from the study's ranked redesigns.

The arbiter of run ts-gatecli-task-gate left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the gap. Ranks 1 and 4 are built as the board entry asks, with rank 4's 3 s timeout row kept per PATTERN-test-speed. The after figures, measured at a load near 30, are reported in the change description as the Measure section asks. The fixer changes no code for F3, and later rounds do not raise it again.
