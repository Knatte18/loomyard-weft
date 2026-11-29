# sheddriver: settle known stops within the settlement table's bound

The Go driver now settles several mechanical stops itself, where it used to hand them back or call the stop tackler.
New rows in `decideDrive` give each a bounded retry:

| Stop | What the driver does | Table class |
|---|---|---|
| Board claim push refused (held board lock or moved ref) | board sync, then re-step | `board-claim` |
| Agent never ready, strand lost, fixer spawn failed, session timed out | re-step, which starts the row's producer afresh | `agent-failure` |
| Stuck on a failed gate in the multi-LLM producer or burler-fix | re-step in a fresh producer session | `gate-attempts` |
| Bounce budget exhausted | re-step, which grants one more budget | `bounce-budget` |

The bound comes from `stopclass.Settle`, given the class, the run's autonomy level and `CountAtRow`'s counts at the row.
The table currently grants at most one settle per class per row, so the four agent failures share one.
At autonomy `true` or `unattended`, the third or later halt at a row gets no retry, even with its class's settle unspent;
that halt count covers every counted stop at the row, whatever its class.
A settle within the bound sends no notice and leaves a settle record carrying the class.
A stop past it is handed back with the table's verdict.
A stop that none of the driver's rules names still goes where it did before.

## Design points

- **No matching on message text.**
  A failed stop is classed by its transient class and a blocked one by a Stuck cause,
  except the bounce budget, which matches the `shedengine.ReasonBounceBudgetExhausted` prefix.
- **New transient classes** `board-claim`, `strand-lost` and `fixer-fork`.
  `shedtransient` reads them from `boardengine.ErrClaimPushRefused`, `shuttleengine.ErrStrandGone` (now exported)
  and `websterengine.ErrFixerFork`.
- **A fixer spawn failure overrides an earlier mark.**
  The seam the fixer starts through already marks it as a never-ready start,
  so `shedtransient.Class` matches `ErrFixerFork` first and `Mark` re-marks an error whose class differs.
- **New `stuck_cause` field** on history entries, `gate-attempts` or `session-timeout`,
  set through `OutputPointer.StuckCause`.
  The multi-LLM producer sets both and burler-fix sets `gate-attempts`.
  `gate-attempts` marks any failed gate there, including one that ended before its attempts ran out.
  A webster row stuck on its verify gate carries no cause, so the gate rule does not re-step it.
  The engine never routes on it, and two halts fold only when their causes match.
- **One counter for fresh starts.**
  In a Go-driven run, batten's included, the step loop no longer makes its own immediate re-step
  of `agent-start`, `board-claim`, `strand-lost` or `fixer-fork` (`LoopSpec.LeavesToDriver`),
  so the bound counts every one.
  Prompt-driven runs keep the loop's re-step, as does a run whose seed cannot be read.
- **The board-claim rows need `Deps.BoardSync`**, which only batten wires, for `Worktree-Create`'s claim.
  A failed sync hands the stop back without re-stepping.
  Only a claim write wraps `ErrClaimPushRefused`; other owner writes fail as before.

## Limit of the fixer-fork class

Only the cold verify-gate fixer and the plan fixer raise `ErrFixerFork`.
Today `webster fix-verify` and `webster fix-plan` return that failure to the webster master session,
so the class reaches a row only when a spawn failure ends the webster row.
The fixer fork the master session spawns itself is not covered, since no Go error carries its failure.

## Merge danger

**Door:** one-way
**Blast radius:** shed

The door is one-way because `stuck_cause` is a new field in the persisted status record, and a revert leaves it there.
It is additive: a reader that does not declare it ignores it.
