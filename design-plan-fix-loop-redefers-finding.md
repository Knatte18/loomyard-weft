# Plan fix loop re-defers a carried finding the fixer cannot close

`plan-fix-loop-redefers-finding` · Note · bug, burler, loom

Imported from [issue #337](https://github.com/Knatte18/loomyard/issues/337).

The plan review/fix loop cannot close a finding that carried over from an earlier round, and it repeats the same deferral every round.

What happened: in the Plan-Burler-Fix step, a finding carried from round 2 into round 3 offered two resolutions.
One needs simulation readings from a driver; the other needs a new entry in the run's decision record by the parent.
Both lie outside the fixer's write surface.
The fixer prompt forbids messaging the parent about the review except to flag a ruling, so the fixer cannot request the decision either.
Round 2 deferred the finding, and round 3 deferred it again without changing anything.
The history shows Plan-Burler-Review, Plan-Burler-Fix and Plan-Bouncer routing "stuck" repeatedly, round after round.

Why this is abnormal: a finding that needs a parent decision has no path to the parent, so the loop spins until some other limit stops it, and each round costs a review and a fix invocation with no change.

What to do: give the fixer a way to hand a carried finding that needs a parent decision or out-of-surface work to the parent (for example a creel request that is not treated as flagging a ruling), or have the loop escalate when a finding carries over unchanged across rounds instead of re-running review and fix.

Provenance: task `frosk-scorecard`; notes `burler-plan-r3.md`, `loom-halt-2.md` (history of repeated Plan-Burler-Review / Plan-Burler-Fix stuck entries).
