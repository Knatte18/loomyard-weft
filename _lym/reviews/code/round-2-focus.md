---
round: 2
focus:
  - "`internal/landingshed/finalize_gather.go`, `gatherBatch`: does the wait end when another run's batch lands the caller's queue entry, or marks it failed or conflict, while the caller sleeps, and does each failed read or pause exit behave as the function's doc comment says?"
  - "`internal/landingshed/finalize_gather.go`, `timeToFinalize` and `runsDue`: for a sibling that outstays its current row's median (awaiting the operator at PR-Review, blocked on a gate slot or Drift-Await, or dead with a status still reading running), how long does the landing wait, and do the doc comments, `pattern/PATTERN-landing.md` and `_lym/landing/summary.md` describe that behaviour?"
  - "`timeToFinalize` and `Finalize.Call` in `internal/landingshed/finalize.go`: how is a sibling at Finalize that has not yet called `joinQueue` treated, and does the reason `_lym/landing/summary.md` gives for that treatment hold against the order of steps in `Call`?"
  - "`internal/landingshed/finalize_gather.go`, `rowVisits` and `rowMedians`: does a visit's length include halt, pause or operator gaps between consecutive history entries of one row, which `internal/shedengine/status.go` says no step ran in?"
  - "Tests for `gatherRuns` and `readGatherRun` in `internal/loomcli/landinggather.go`, for the `gatherBatch` call and its first-pass guard in `Finalize.Call`, and for the exits of the wait in `internal/landingshed/finalize_gather_test.go`: would each fail if the behaviour it names broke?"
  - "`contracts/orchrole/role-landing-halts.md`, the Finalize row comments in the recipes under `contracts/recipes/`, and `pattern/PATTERN-daemon-wakeups.md`: do they describe Finalize's order and its long waits consistently with the code?"
---
