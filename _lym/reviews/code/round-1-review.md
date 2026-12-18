---
verdict: APPROVED
---

No finding survives consolidation.
The three lenses (code-correctness, code-affected-set, code-scope) each returned no finding, and the handler's holistic review found none.

## Focus entries

- `coverStall` under a wait: driven.
  A chased stall under a standing wait now covers no stall (`internal/dobbyengine/knockoff.go:421`).
  When a wait starts, a stall it covered and that has not been chased has `CoveredAt` cleared and `LiftedAt` set to now, so its chase interval restarts from the lift.
  When the wait expires, the waited stall covers stalls not yet chased again and sets `CoveredAt` anew.
  A stall already chased stays uncovered through the early return on `ChasedAt`.
  Both follow the field contracts at `knockoff.go:268-273`.
  Not a defect.
- `TestKnockOffs_ChaseWait` table: driven.
  Both rows compare the full list of chase keys with `cmp.Diff`, repeats included, so they are as strict as the base subtest.
  The arbiter row opens the arbiter stall at the halt's stop (`stoppedAt` gives HistoryLen 4, and `stallPlace` keys a stop by row, history length and repeats).
  Its second tick lands exactly at `driverStartGrace` under the fake clock, so the chase is deterministic.
  The row would fail at the base, where the waited halt covered every kind but a question.
  The question row keeps the base case.
  Not a defect.
- Prose: driven.
  The `doc.go`, `knockoff.go` header and `coverStall` comments state the new rule, and each is self-contained.
  The `template.yaml` clause on the lym pause matches `readPauseStall` (`pausestall.go:24`), which opens the stall once the pause has stood the quiet window of awake time.
  It also matches `doc.go`, which chases that stall `beam.halt_chase_min` later.
  No other copy of the template text exists.
  Not a defect.
- Scope against the nine concerns: driven.
  The diff fixes the knock-off wait concern and the halt-chase text concern.
  The change description's "Design decisions" section gives a reason for each of the other seven being dropped, and the code read bears each reason out:
  the stencils quote `'<stall-key>'` and name `chase-wait`, `requireLines` pins the total chase count, `readPauseStall` lifts the hold, `runnotice.go` reads paused batten runs, `tenderengine.Pause` clears the lym reason, and `holdRuns` sets one.
  Not a defect.

## Holistic notes

- The commit carries a `Root-Cause:` trailer, and it names the predicate the diff changes.
- The change makes no `Pattern-Departure:` or `Loosened-Check:` claim, and declares no PATTERN changes.
- The `two-way` door and the `dobbyengine` blast radius hold.
  The diff changes no record format and no setting's meaning, and pushes nothing outward.
- One behaviour change is deliberate, not a defect.
  A chased idle stall under a wait no longer covers a later row-overrun stall at its row, so that overrun stall is now chased.
  This follows from the rule that a wait answers only its own stall, which the new comments state and the board entry's concern asks for.
