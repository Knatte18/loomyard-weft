# Decide what follows from the stall watch study

`stall-watch-holes-decisions` · Note · feature, dobby

Depends on: [`stall-watch-holes`](design-stall-watch-holes.md)

The report `docs/research/stall-watch-holes.md` names five causes for runs that stood with no one acting.
These findings ask for a decision:

- **API error in a session's first turn (cause 1):** the dobby never reads it, since the `StopFailure` hook line is dropped.
  Should `step-loop-idle-stalled-unbounded`, which covers the stall but asks only about the step loop, take this in?
- **Pauses lym sets itself (cause 2, `lym-pause-holds-stall-watch`):** should the watch chase a run under such a pause, and after how long?
- **A stall told once (cause 4, `stall-told-once-then-silent`):** how often should a standing stall be told again, and to whom?
  Should an idle or overrun stall ever reach the operator?
- **The piecer's hold (cause 5, `piecer-hold-always-refused`):** may a piecer hold and revive the run it was started for, or should it lose those verbs?

Cause 3, `batten-halt-chase-wrong-verb`, is a plain bug and needs no decision.
