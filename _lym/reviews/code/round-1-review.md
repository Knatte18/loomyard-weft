---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/shedengine/run.go#routedInCause
    summary: A budget halt can name a stale cause, because routedInCause returns the latest Stuck routed to the row anywhere in history and never stops at the entry that began the row's current visit (a goto, an OnDone Done, a reroute or a skip).
    fix: "In internal/shedengine/run.go, rewrite routedInCause to read only the entry that brought the run into its current visit. Walk history back from the end and skip each entry whose Producer is row, whose Outcome is not OutcomeGoto, and whose RoutedTo is empty: these are the row's own halts and failures, such as a BudgetCapped Stuck a resume follows, and they keep the run at the row. The first entry left is the arrival. Return the clause only when that entry has Outcome Stuck, RoutedTo == row and a non-empty Reason. Return \"\" for anything else: a goto entry (Producer == row, Outcome OutcomeGoto), a Done, a reroute, a skip, one of the row's own Stucks routed elsewhere, or an empty history. This keeps the issue's case: after a resume, the last entry is the Bouncer's BudgetCapped Stuck, which is skipped, so the Code-Burler-Fix entry before it is named. Update the routedInCause doc comment and the ReasonBounceBudgetExhausted comment to say the clause names the Stuck that brought the run into the halting visit. In _lym/landing/summary.md, reword the design bullet that begins \"Only the latest Stuck routed to the halting row is named\" to match. Turn TestRun_BudgetHaltNamesTheStuckThatRoutedThere in internal/shedengine/run_routing_test.go into a two-row table. The first row is the current case, unchanged. The second seeds the same Fix and Bouncer entries followed by a goto entry onto Bouncer, built as goto.go:168 builds one, and expects the exact text \"bounce budget exhausted for Bouncer; way forward: resume the run\". Unverified: that the second row fails against the current routedInCause; it should, since the scan passes the goto entry."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-status-spec.md:54
    summary: The status-file contract does not describe either new persisted shape. A routed Stuck history entry now carries reason, and the bounce-budget error now has a cause clause before its resume clause.
    fix: "In contracts/specs/loom-status-spec.md, extend the error comment's bounce-budget line, now reading 'an exhausted bounce budget starts \"bounce budget exhausted\" and carries the told resume clause after it'. Say that before the resume clause it names the producer and one-line reason of the Stuck that routed the run into the halted row, when that Stuck named one. In the history comment, after the line on routed_to for a Stuck entry whose on_stuck edge bounced the run, add that such an entry also carries \"reason\", the producer's one-line reason, omitted when it named none."
---

### [MEDIUM] Budget halt can name a Stuck that did not route the run into the halting visit

**Location:** `internal/shedengine/run.go:776-791` (`routedInCause`), called from the budget arm at `run.go:442`.

**Issue:** `routedInCause` skips every entry that is not a Stuck with `RoutedTo == row` and returns the newest Stuck that matches, wherever it sits in history.
Several arrivals record no such entry, so the scan passes over them to an older Stuck:
- a goto onto the row: `goto.go:168` and `goto.go:305` append an `OutcomeGoto` entry with no `RoutedTo`;
- an `OnDone` edge into the row: the Done entry is written by `appendHistory("")` at `run.go:478`, and `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml` shows Drift-Verify routing into `Code-Bouncer` by `on_done`;
- a reroute (`reroute.go:59`) and an entry-gate skip (`entry.go:55`).

Take a goto onto a budget-halted `Code-Bouncer`, which grants no budget. The Bouncer's next Stuck halts again and names the `Code-Burler-Fix` gate failure from before the goto as the Stuck that "routed here".
An earlier generation's fixer Stuck can be named the same way after the run re-enters the row through `OnDone`.
The change description says the halt names "no cause rather than an older, unrelated one", but that holds only when the newest matching entry has an empty reason.
The issue's own case is handled correctly, and so is a resume after a budget halt.

### [LOW] The status-file contract does not describe the routed Stuck's reason or the new budget-halt clause

**Location:** `contracts/specs/loom-status-spec.md:54` (`error` comment) and the `history` comment below it.

**Issue:** The spec lists the optional keys each kind of history entry carries (`routed_to`, `reroute_capped`, `stuck_cause`, `block`), and it describes the bounce-budget `error` as the prefix followed by the resume clause.
After the diff, a Stuck routed by `on_stuck` persists `reason` (`run.go:449-451`, `status.go:126-128`), and the budget halt carries a `; <producer> routed here stuck: <reason>` clause before its way forward (`run.go:442`).
The contract's readers learn neither shape.

## Rejected

- code-tests LOW, `TestStep_BudgetArmIgnoresProducerReason` named misleadingly: the diff does not touch this test, and the halting call's own reason is still ignored, which is what its name says. The clause comes from the earlier routed entry, a different source, and the rubric's "Tests still check what they say" applies only to tests whose limits the diff changed.
- Fold keeping a stale reason (noted in passing by code-affected-set): the correctness lens traced `appendOrFold`. The fold keeps the last element's fields, but both folded entries share Producer, Output, RoutedTo, StuckCause and GateAttempts, so they come from the same exempt routed Stuck. A different reason across the fold only changes which of two equivalent texts is shown. No defect.

## Focus notes

Every focus directive was driven; none was departed from.
- `routedInCause` choice of entry: F1.
- The routed Stuck arm against `appendOrFold`, `recordedVerdict` and other history readers: `recordedVerdict` compares only length and `Repeats`, and no reader branches on `Reason` outside skipped entries. No defect.
- The chain from the fixer's gate reason (`burlerfix.go:404`, `gateFailedReason`) through the step log, the step envelope, the status error and the halt note (`loomcli/halt.go:137,168`): carried. `reroute.go` arms leave `Reason` unset on reroute entries, which `routedInCause` skips. In the paused-while-routing case, the step keeps the pause reason, as the `StepResult.Reason` doc says.
- A non-empty `StepResult.Reason` on a running step: `shedverbs/loop.go` reads `reason` only once `continue` is false, the AfterStep halt note acts only on blocked or done, and `driverules.go:294` applies only to paused stops. No consumer reads it as a halt.
- Merge danger: `two-way` holds. The history `reason` key already existed and decodes in older binaries, and every reader of the budget halt matches by prefix. `shedengine` is where the changed behaviour lives.
