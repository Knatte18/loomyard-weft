# Name the stuck that routed a row into its bounce-budget halt

When the burler fixer's gate fails, `Code-Burler-Fix` returns Stuck with a reason naming the gate failure and its findings file, and its `OnStuck` edge routes the run to `Code-Bouncer`.
The shed engine discarded that reason on every Stuck it routed onward: the step logged `reason=""`, the history entry kept nothing, and the bouncer's following budget halt read only `bounce budget exhausted for Code-Bouncer; way forward: ...`.
Learning what stopped the run meant searching the traces.

## What changes

- `internal/shedengine`: a Stuck routed by `OnStuck` keeps its producer's one-line reason on its history entry (`reason`, which until now only skipped entries carried).
  When the run stays running, the step's `Reason` carries it too, so the step log and the step envelope show it.
  The persisted `error` stays empty, as before.
- A bounce-budget halt at a row names the latest Stuck that routed the run there, when that Stuck recorded a reason:
  `bounce budget exhausted for Code-Bouncer; Code-Burler-Fix routed here stuck: gate did not pass after N attempts; findings: <path>; way forward: ...`.
  The halt still starts with `ReasonBounceBudgetExhausted`, which every reader matches by prefix.
  The halt note is built from the status `error`, so it carries the cause with no change of its own.
- `internal/shedadapters`: the bouncer's re-bounce reason now says `no round 1 report is on disk` in place of `round producer returned no report`.
  The fixer had written its report and the failed gate set it aside under a stamped name, so the old wording was wrong.

## Design decisions

- The cause is carried by the engine, not by the bouncer reading the fixer's files.
  The bouncer stays generic over the round producer opposite it, and any row whose budget a routed Stuck exhausts gets the same cause.
- Only the latest Stuck routed to the halting row is named.
  When that entry recorded no reason, as an entry an older binary wrote does, the halt names no cause rather than an older, unrelated one.
- `TestStep_StuckReasonIgnoredWhenBouncing` pinned the old dropping of the reason; it becomes `TestStep_BouncingStuckKeepsItsReasonOutOfTheError`, which pins the step reason and history entry while the persisted error stays empty.
  `TestRun_BudgetHaltNamesTheStuckThatRoutedThere` is the regression test: a fixer Stuck routed to a bouncer whose budget is spent must appear in the halt's exact text.

## Merge danger

**Door:** two-way
**Blast radius:** shedengine
