# The shed driver settles known stops itself within the table's bound

The Go shed driver now settles four mechanical stop classes by rule.
Before, these stops went to the tackler agent or were handed back.
Each class gets the settles `stopclass.Settle` grants it at its row and no more.
A stop past that bound is handed back with the table's verdict.

## What the driver does now

New rows in `decideDrive` (`internal/sheddriver/driverules.go`):

- **A refused board claim** at Worktree-Create gets a board sync, then a re-step.
- **A failed agent** gets a fresh start of the row's producer.
  That covers a launch that never became ready, a lost strand, a failed cold fixer spawn and a session that timed out.
- **An exhausted bounce budget** gets a resume.
  A re-step of a budget-capped halt grants one more budget, as the parent's resume does.
- **A Stuck after the row's gate attempts ran out** gets a re-step.
  The gated session has ended, so the producer starts a fresh one.

A settle within the bound sends the run's parent no notice.
It leaves a go-rule `restep` settle record that carries the stop's identity and class, and `CountAtRow` reads that record as one of lym's settles at the row.
Counts run over the row's whole history, so a hand-back, a resume, a driver restart or a completed wake past `wakeRestartGap` never restores the bound.
At `beam.autonomy` `true` or `unattended` the third stop at a row reaches `settle: operator`, whoever settled the first two.
The tackler still takes every stop no row names.

## How each class is raised

Each class but the bounce budget's is raised as a named kind where the stop starts, so no row matches on message text:

- `boardengine.ErrClaimPushRefused` wraps a claim write's push that origin refused or a held board lock kept deferred.
  An unreachable origin keeps its own `ErrOwnerOriginUnreachable`.
- `shuttleengine.ErrStrandGone` is the strand-gone sentinel, now exported.
- `websterengine.ErrFixerFork` wraps a failed spawn of the cold verify-gate fixer or the plan fixer.
- `shedtransient.Class` maps those three to the new transient classes `board-claim`, `strand-lost` and `fixer-fork`.
  A never-ready launch keeps `agent-start`.
- `shedengine.OutputPointer.StuckCause` lets a Stuck verdict name its cause, and the engine copies it onto the entry's new `stuck_cause` key.
  The seat producer marks a timed-out chair or writer `session-timeout`.
  The seat and burler-fix producers mark a gate that ran out of attempts `gate-attempts`.
  Two halts fold into one entry only when their causes match.
- The bounce-budget row matches the `shedengine.ReasonBounceBudgetExhausted` prefix, as before.

`Deps.BoardSync` is a new optional seam.
Batten wires it to `boardengine.Sync` over the hub's board.
Left unwired, it removes the board-claim rows, and such a stop meets the later rows unchanged.

## Design decisions

- The three error classes ride the existing transient mark.
  It already carries a failure's class from the producer boundary through the status file and the step envelope to the driver.
  As with `agent-start` today, the loop makes its one immediate re-step of such a failure before the driver sees it.
  The other readers of `shedtransient.Class` now treat these failures as transient too.
- `ErrFixerFork` covers the cold verify-gate fixer and the plan fixer spawns only.
  The in-session fixer fork is spawned by Master's agent, and no Go error carries its failure.
  The `fix-verify` and `fix-plan` verbs return a spawn failure to Master today.
  So the kind reaches the driver only when such a failure ends the webster row, and that is the bound of this class.
- A gate-attempts Stuck and a session timeout are verdicts, not errors, so they carry a Stuck cause rather than a transient mark.
  The transient mark never goes on a verdict.
- A claim whose pull could not bring the board up to date is not classified; only a refused push is.

## Tests

- `TestGoDriver_BoundedRowsSettleOnceThenHandBack` pins each row over two stops of its class at one row.
  The first is settled with no notice and leaves a go-rule re-step record of the class; the second is handed back with `settle: orch` at two halts.
  It also pins that the board is synced once.
- `TestGoDriver_ThirdAgentFailureAtARowIsSevere` pins the three-failure case: a fresh start, a hand-back, a resume and a third failure reach `settle: operator`.
- `TestGoDriver_WakeRestoresNoLymBound` pins that a wake past `wakeRestartGap` restarts the repair count but not lym's bound.
- `TestDecideDrive` gains rows for each class within and past the bound.
  It also gains look-alike stops whose text names a class but whose kind or cause does not, which still go to the tackler.
- `TestClassAndMark` classifies the three new named errors, `TestStep_StuckCauseOnItsEntry` pins the cause on the history entry and its fold, and the seat producer's tests pin the causes it names.

## Merge danger

**Door:** two-way
**Blast radius:** sheddriver
