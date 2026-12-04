verdict: fixed

## Parent changes

- `internal/shuttleengine/claudeengine/launchroom.go`, `accountreserve.go`, `sessionledger.go`, `pacing.go` and `internal/shuttleengine/accountroom.go`, `run.go` (a fresh `auto` launch in a task worktree waits for account room): no conflict with D10. The wait reuses the existing reservation path and session ledger, and adds no new config-directory or host path that an area would need to map.
- `internal/shuttleengine/accountroom.go` and its `PATTERN-daemon-wakeups` bullet and `unboundedWaitFiles` row: no conflict; they merged cleanly beside the task's own row.
- `internal/proc/memorycap_test.go` (a larger test cap and `GOMAXPROCS=2` for the `RLIMIT_DATA` fallback): no conflict with D9. It covers the host fallback, which D9 keeps for a refused cap.
- `internal/dobbyengine` (operator park holds a released task; the view says where its runs were listed): no conflict with D3's dobby spawn-site refusal, which these changes leave untouched.
- `internal/heddleengine/glossary.md` (the `task` line's autonomy wording): no conflict with D16. The merged glossary still carries the `area` line.
- `internal/lymdirs` (the farm's dpkg status file and run user): no conflict; these are farm-machine paths outside the area's grants.
- The gate, gate slot, farm, landing, loom, board, beam, batten and stencil changes, and the docs and pattern changes outside `PATTERN-daemon-wakeups`: they lie outside the packages and decisions of the record, and no decision covers them.

## Fixes

- `5e799fb9e` lists `internal/areaengine/supervisor_linux.go` in `unboundedWaitFiles` and describes the supervisor's once-an-hour refresh check in `PATTERN-daemon-wakeups`. This fixes `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor/tickers_stay_in_declared_files`, which refused the D5 refresh loop's `time.NewTicker` outside the declared files.
