---
round: 2
focus:
  - "In `internal/shedengine/run.go`, `routedInCause` (called from the bounce-budget arm): for each way a run arrives at or stays on a row (on_stuck route, on_done edge, goto, reroute, entry-gate skip, the row's own halt or failure followed by a resume, folded history entries), does the halt name the Stuck that brought the run into the halting visit, or no cause at all?"
  - "Do the doc comments on `routedInCause`, `ReasonBounceBudgetExhausted` and the `shedengine` package, the `error` and `history` comments in `contracts/specs/loom-status-spec.md`, and the design bullets in `_lym/landing/summary.md` each describe what the code now does?"
---
