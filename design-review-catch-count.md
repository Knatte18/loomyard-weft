# Study: what review rounds and gates caught before landing, and the bugs that escaped

`review-catch-count` · Task · research, burler, gate, docs · starting · Worktree-Create

## Why

An outside review asked what LoomYard's review rounds and gates buy over a one-shot agent, and no figure answers it.
A one-shot agent lands what its first pass wrote; what LoomYard's rows fixed before landing is a floor on what one-shot would have shipped.

## Study

From the records of runs landed on this hub, count per run:

- the review findings fixed before landing, by row (Plan review, Code-Review, PR-Review) and by severity as the review recorded it;
- the gate failures fixed before landing, by gate and tier, red-first excluded;
- the escaped bugs: later commits that fix a bug, whose changed lines `git blame` traces to a commit carrying a `Lym-Landing:` trailer.
  Each counted escape names the fixing commit, the landing it traces to and why the fix counts as a bug fix.

Report the medians and totals, and the escaped bugs per landed run, in `docs/research/` with a line in its index.
State plainly what the counts cannot show: a finding fixed is not proof a one-shot agent would have made the same mistake.
This study leaves halt counts out; `stop-classes-remeasure` covers those.

## Cap

The runs landed on this hub from 2026-11-15 onward, at most 40, read from their records; no run is re-run and no agent is spawned for it.
The escaped-bug search covers commits on `main` up to the study's start.
The report names the window it read.
