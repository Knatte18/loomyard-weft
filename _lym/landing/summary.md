# At full autonomy, re-run once a landing halted on a transient kind

A landing whose gate halted only on test packages over their time budget, or on memory pressure, now lands on one automatic re-run at `beam.autonomy` `full`.
Before this change every landing halt was handed back and waited for an operator resume.

## What changes

- `internal/landingshed` names the cause of every landing halt as a `HaltKind`, one kind per cause that `HandsBack` admits.
  The gate halts (runner crash, memory pressure, config refusal, budget-only failures) take theirs from `gateHaltKind`.
  The fixer, fix-review, dirty-tree, moved-remote-ref, lock-record and pawl escalate halts name theirs where they halt.
  `HaltKind.Transient` is true for `HaltBudgetOnly` and `HaltMemoryPressure` only.
- `internal/shedengine` records the kind as `Status.HaltKind` (`halt_kind`), written by the new `persistHalt` for a halting Stuck.
  Every other status write clears it, so a stale kind never outlives its halt.
  A status file without the field decodes as before.
- `internal/sheddriver` gains a landing re-run rule.
  It reads the kind from the run's status, never the halt's reason text, so a restarted driver sees it.
  It re-runs when the `landing-rerun` row answers lym at the run's level, the kind is transient, and the row's visit holds no earlier re-run.
  Otherwise the halt is handed back as before; that covers a second transient halt in the same visit, and every non-transient kind.
  A package over budget on both runs is therefore still handed back.
- The re-run is a settle record the driver writes with `shedrun.SettleLandingRerun`.
  It is a hub event of class `lym-settle` with actor `lym` (`hubevents.ActorLym`), and the report engine credits it to the shed.
- `internal/landingshed/doc.go` now says a run at `full` takes one re-run of a budget-only halt.

## Design decisions

- The re-run is counted from the settle records and the status history, not from driver memory, so a restart grants no second one.
  A visit is the run of history entries at the row ending at the halt; a goto onto the row starts a new visit.
- The rule asks the settlement table twice: the `landing-rerun` row decides whether lym acts,
  and `ClassLanding` at the row's halt count still sends a third halt of the row to the operator.
  `ClassLanding`'s lym bound stays 0, since the re-run is taken before the class's settle.
- The transient set is two kinds because both are caused by machine load and neither judges the code.

## To check

- Confirm that `halt_kind` is persisted by a halting Stuck and cleared by the next write: `internal/shedengine/refusal_test.go` pins it.
- Run a landing at `full` whose gate halts on one package over budget, and check it lands on the re-run with a `lym-settle` event.
  The driver tests cover the rule, but no live landing was run.

## Merge danger

**Door:** two-way
**Blast radius:** landing
