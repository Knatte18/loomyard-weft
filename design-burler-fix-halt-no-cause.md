# Code-Burler-Fix gate halt reason does not name the failure that stopped it

`burler-fix-halt-no-cause` · Note · bug, loom, burler

Imported from [issue #550](https://github.com/Knatte18/loomyard/issues/550).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `/.lym/verify/verify-16.log`.

A run halted `blocked` at `Code-Burler-Fix` with a reason that does not say which failure stopped the gate:

> Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The gate merged the parent branch's tip <sha> and ran again on the merged tree; full log: <worktree>/.lym/verify/verify-16.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled runs the fixer again over the same review, and its gate runs again

This is abnormal because the reason asks the reader to settle "that" without naming it.
The only pointer is a log inside the task worktree, so the halt note, which outlives the worktree, records no cause.
The `Darn-Write` verify halts of other runs carry the failure lines and a log tail.

What to do: put the failure lines of the stopping run, and its way forward, into the `Code-Burler-Fix` halt reason.

Provenance: heddle-launch-la-followup-a3d1c9/loom-halt-3.md
