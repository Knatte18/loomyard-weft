# Name the stuck that routed a row into its bounce-budget halt

When the `Code-Burler-Fix` gate failed, the row's `stuck` routed to `Code-Bouncer`,
which could then halt the run on its spent bounce budget.
The halt named only the budget, and the fixer's step recorded an empty reason,
because `shedengine` dropped the producer's reason on every `stuck` routed by `OnStuck`.

Now:

- A routed `stuck` keeps its producer's reason, as one line, on its history entry.
  The step also reports it as its reason when the run stays running.
- A bounce-budget halt names the producer and reason that routed the run into the halted row,
  as `; <producer> routed here stuck: <reason>` before the way forward.
  After a failed fixer gate, that reason is the fixer's gate-failure text.
- `Code-Bouncer`'s re-bounce reason and log line now say `no round 1 report is on disk`
  instead of `round producer returned no report`, since the fixer may have written a report that was then archived after its failed gate.

`contracts/specs/loom-status-spec.md` describes the new history `reason` and the halt's cause clause.

Closes #422

## Design decisions

- The fix is in the engine, so it applies to every row with an `OnStuck` edge, not only `Code-Burler-Fix`.
- Only the `stuck` that began the current visit of the halting row is named.
  The row's own halts and failures keep the visit going.
  A goto, `Done` or skip does not let an older cause through.
- No cause clause is added when that `stuck` gave no reason.
- The clause sits between the `bounce budget exhausted` prefix and the way forward, so prefix matching still works.

## To check by hand

- Check that `routedInCause` in `internal/shedengine/run.go` never names a stale cause in a budget halt.
  `TestRun_BudgetHaltNamesTheStuckThatRoutedThere` covers the goto case and the row's own halt,
  but has no case for arrival through a `Done` edge, a reroute or a skip.

## Merge danger

**Door:** two-way
**Blast radius:** shed
