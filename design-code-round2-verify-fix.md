# Check a continued BLOCKING fix with the Bouncer's verify, not a full second round

`code-round2-verify-fix` · Task · enhancement, burler, loom, arbiter · starting · Worktree-Create

From `docs/research/run-time-savings-study.md`, rank 3.

In the week of 2026-12-05 to 2026-12-11, round 1 returned BLOCKING in 108 of 296 reviewed darn runs; `blocking_escalates: true` sends that to the arbiter, and 66 circling decisions read `continue`.
Round 2 ran in 106 runs: review median 167 s, fixer 229 s in 69 of them, judge 21 s.
It raised a BLOCKING finding in 31 runs, only MEDIUM, LOW or NIT findings in 49, and nothing in 26.

Change: when round 1's fixer reports a BLOCKING finding fixed and the arbiter continues, let the Bouncer's verify pass (median 18 s) check that fix instead of a whole review round, and run round 2 only when it finds the fix incomplete.
First read the 31 round-2 BLOCKING findings: whether each was the round-1 finding left open or a new defect.
Saving: up to 4.9 minutes a round-2 run, 1.5 minutes a run.
Size: medium.
