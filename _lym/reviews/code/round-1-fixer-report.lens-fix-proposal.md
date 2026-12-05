```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the fixer's proposals for F1, F2, F4 and F5 as carried out, from the context I already hold.

**Findings**

1. MEDIUM — the in-pane warning and the new doc line promise a check and relaunch that the F1 guard now drops without telling the operator.
   - Changed text: `checkOrchAccount`'s warning in `internal/orchcli/moveaccount.go` ("the orch's account is checked once it exits, by a detached process that relaunches the orch when the check fails"), and the F4 line in `docs/reference/claude-accounts.md` ("runs once the bring-up exits").
   - Case: `lym beam start --all` run from the orch's pane keeps its process through every owned beam, as the review's F1 states. The move's wait runs out after `moveAccountWaitCap` (30s) and the new guard returns an error. The orch stays on its old account.
   - The warning and the doc line say nothing of that bound. The only record of the abort is a line in the watch log. The bring-up's own warning has already been printed as a promise.
   - Evidence: the new guard `afterPID > 0 && proc.IsAlive(afterPID)` after `awaitExit`, with `moveAccountWaitCap = 30 * time.Second`.
   - Proposed remedy: say in the warning and the doc line that the relaunch happens only when the command exits within the wait, and otherwise that `lym beam start` has to be run again from outside the pane.

2. LOW — the guard tests `proc.IsAlive`, which counts a zombie as alive, so an already-exited but unreaped starter makes the move abort.
   - Changed text: `if afterPID > 0 && proc.IsAlive(afterPID)` in `moveAccountCmd`.
   - Evidence: `internal/proc/doc.go` says `IsAlive` "answers a signal, which a zombie still does", and `IsRunning` is "alive and not a zombie". Before the fix, a zombie starter only delayed the relaunch by the 30s cap, and the relaunch then went ahead. Now the same case aborts it.
   - The window is narrow, since the starter's parent normally reaps it. Using `IsRunning` for the guard and for `awaitExit` would remove it.

3. F2 (Windows `IsAncestor`) and F5 (`StartAccountMove` doc comment): no findings.
   - F2: the walk stops at a repeat and at pid 0. A reused parent pid can at worst give a false "ancestor", which only routes the bring-up to the detached move, and the F1 guard still covers that case.
   - F5: the restored lines are correct and self-contained.

**Tool calls:** none. The context already held every changed file and the review.

**Throwaway repositories:** none created.
