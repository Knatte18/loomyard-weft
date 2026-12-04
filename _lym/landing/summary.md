# gatecli: say and record why a test tier run stays off the farm

Whole tier runs started by Finalize have been running on the local machine while a farm was available to other runs,
with nothing printed or recorded to say why.
`farmBar` is not what keeps them local: the machine choice in `placeTier` does, and its reason was never written down.
This change makes each placement explain itself.
It does not change the chooser, so those runs are not expected to move to the farm yet;
a fix waits for a trace that names the cause.

## What changes

- A run the machine choice keeps local now prints a stderr line, under `auto` too,
  with both expected finishes and the run time and wait behind each.
  When the run was already waiting locally and stayed although the farm's finish was lower,
  the line adds that the farm was not a tenth ahead.
- A run that gets local slots after the farm went down during the wait, or on a wait whose weighing had picked the farm,
  prints that the farm is no longer up.
- A barred run still prints its bar only when the call asks for the farm (`--host farm` or a farm `beam.gate_host`).
- Every placement, barred or weighed, is logged at Info as `gate test: tier run placed`,
  with the machine, the cause and, when the machines were weighed, the pick and its figures.
- Tier run records gain an optional `placement` field (`gateslot.PlacementRecord`):
  the machine, the cause, and the weighing with its finishes, run times, waits,
  the local pool's holders and waiters, the farm's queue report, the machine already waited on and the run's priority.
  That is enough to work out the pick from the record later.

## Design notes

- A weighing made after the farm dropped names no farm, so it does not replace the last weighing of both machines.
- A grant that arrives while the run is moving its wait is recorded with the weighing that picked the wait it came from.
- When a farm attempt is run again locally, the farm attempt's record keeps `farm`.
  The local rerun's record says `local` with the fallback cause and carries the original weighing.
- The placement logic moves out of `runGreenAware` into `execution.placeRun` in `farmroute.go`.
  `Choice` now also returns each machine's run time and wait.
- `BudgetFinding`, `BudgetNotice` and `TestTime` move unchanged from `runlog.go` to `budgetrecord.go`,
  and the file-length ratchet entry for `runlog.go` is lowered.
- The tier-timeout integration test uses a 3 s helper unit instead of 500 ms,
  so the stand-in has time to record itself on a loaded machine before it is killed.

## To check by hand

- On a hub with a farm connected, read the stderr line, the trace and the run record of a whole tier2 run
  that Finalize keeps local, and confirm they name why the farm was not chosen.

## Merge danger

**Door:** two-way
**Blast radius:** gate
