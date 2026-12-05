---
round: 2
focus:
  - "internal/orchcli/moveaccount.go `moveAccountCmd` RunE: after `awaitExit(afterPID, ...)` gives up at `moveAccountWaitCap`, can the move still run `RemoveStrand` while the process that started it is alive? reedengine's `killStrandPanes` snapshots the pane's descendant closure and `reapPIDsBy` force-kills each pid, so settle whether the move can be reaped before `relaunchStrand` runs, for `lym beam start --all` and for `BeamUpWorktree` callers that outlive the start.lock."
  - "internal/proc/proc_windows.go `IsAncestor` and its use as `callerInPane` in `wireCLI` (internal/orchcli/cli.go): settle whether an in-pane bring-up on Windows hands the account check to the detached move, given that reed runs panes there and reaps descendants (internal/reedengine/proctree_windows.go)."
  - "internal/orchcli tests for the in-pane bring-up (accountrenew_test.go `TestStart_LiveOrchAccountCheck` and the move verb's tests): settle whether any test would fail if a bring-up in the orch's own pane with a failing account check left no live orch strand or watcher; the unit rows replace the detached start with a counter and `startAccountMove` returns at once under `go test`."
  - "docs/reference/claude-accounts.md section `The orch's account` and the doc comment of exported `StartAccountMove` in internal/orchcli/moveaccount.go: settle whether each states the in-pane hand-off, the watch-log destination of the child's output and the no-op under go test where its readers need them."
---

The focus names where the round-1 findings sat, restated without reference to any finding.
