# Wait out a farm with no verdict, and give a budget halt one whole reason

A farm outage no longer halts `Darn-Write` or `Code-Burler-Fix` for a person at once.
Their verify check, and the red-first check of a darn writer, now run the command again after a pause,
and halt only when the farm still gives no verdict after the wait is used up.

A budget halt reason also reads whole and gives one way forward:

- The failure report no longer cuts a budget finding's line with `...`.
- A halt reason built from text that quotes a log keeps what comes ahead of the quote, followed by the log's path.
- `Darn-Write` adds only the resume step when the reason already holds a `way forward:`.

Closes #555
Closes #562

## Design decisions

- `verifytree.Verify` does the waiting, when its `Site` is told a `FarmWait`.
  Pauses start at two minutes and double up to fifteen.
- The limit is four hours of pauses per check.
  Each later check of the same row counts its own four hours, so a row can pause longer than that in all.
- The pauses count against neither the writer's run deadline (`GateResult.Waited`) nor `darn.verify_budget_min`.
- The guards check does not wait, since the row's pass stands when it gets no verdict.
  The run of the failed tests alone does not wait either, since the full command follows it.
- The status line shows `verify waiting for the farm` during a pause.

## To check

- Check that the pauses for the farm do not count towards the verify budget: `armOutsideFarmPauses` in
  `internal/loomshed/verifybudget.go` and its use in `internal/loomshed/verifygate.go`.
  The command's own runs still count, including those that get no verdict.
  No test covers this.
- `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor` in `cmd/lym` was not run on this change.
  Run it with `go test ./cmd/lym -run '^TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor$'`.

## Merge danger

**Door:** two-way
**Blast radius:** verify
