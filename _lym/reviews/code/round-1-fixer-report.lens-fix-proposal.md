No findings.

Task: challenge the reviewer's proposals the fixer applied as proposed (F1–F4).

- F2 (`stop.go`): the terminal-record case holds. `updateRunState` returns nil for `errLeaveRunRecord` (`rundir.go:255`), so `run.state` keeps the folded wait and `finalize`'s save writes it. Both folds are idempotent, so a repeated terminal `updateRelaunchRecord` double-counts nothing. In `Stop`, clearing `unrecordedUsageWaits` after success is safe: the wait is in the record on the non-terminal path, or in `run.state` on the terminal path. The failure path returns before the clear.
- F1 (test): no case where the added failing write is wrong. The write fails while the directory is read-only and `unrecordedUsageWaits` is non-empty. The mutation run failed the test.
- F3 and F4: the doc and summary rewrites match the code as it now stands.

Throwaway repositories created: none.

Tool calls:
1. grep for `errLeaveRunRecord` and `updateRunState` in `internal/shuttleengine/*.go`, to confirm `updateRunState` returns nil for it, which my context lacked.
