```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code (the `moveAccountCmd` guard, Windows `IsAncestor` and the new test), using only my context. No tool calls were made.

Findings:

1. **LOW**: `internal/orchcli/moveaccount.go`, `checkOrchAccount`'s warning, "so the orch's account is checked once it exits, by a detached process that relaunches the orch when the check fails".
   - The new guard breaks this promise. When the starter outlives `moveAccountWaitCap` (30s), the move relaunches nothing and only logs an error.
   - The warning, the `checkOrchAccount` doc and the `beam start` help text still state the relaunch unconditionally.
   - Evidence: the `afterPID > 0 && proc.IsAlive(afterPID)` branch returns before `c.moveAccount`.
   - This is a stale sibling, not wrong code. The warning could add "within 30s of it exiting" or point to the log.

2. **LOW**: `internal/proc/proc_windows.go`, `IsAncestor`.
   - The doc says a pid that is not alive is never an ancestor. The loop compares `current == uint32(pid)` before looking `current` up in the snapshot.
   - On Windows, `os.Getppid()` can return the pid of an already-dead parent. A caller passing that dead pid would get true.
   - The Linux version has the same check order, but there the dead parent is reparented, so it holds there.
   - Evidence: the loop body returns true on the equality before any lookup in `parents`.
   - Impact is small: `PanePID` is the live pane's pid, and the stale-pid case is an edge.

3. **LOW**: `moveAccountCmd`, `proc.IsAlive` after `awaitExit`.
   - `IsAlive` is true for a Linux zombie, as `doc.go` states. A starter that has exited but is not yet reaped would run out the 30s cap and then hit the new refusal.
   - Before the fix, the move would have relaunched in that case.
   - Evidence: `doc.go` lines 14-16 say `IsRunning` is the zombie-aware check. `awaitExit` already used `IsAlive`, so this only turns an existing wait into a refusal.
   - Normal starters are reaped promptly by their parent, so it is unlikely in practice.

Checked and found sound:
- **Guard:** with `afterPID` set to a live pid, the move writes `output.Err` and returns before the lock and renewal. With `afterPID` 0 or a dead pid it proceeds as before. `moveAccount` and `TestMoveAccount` don't pass through the guard.
- **Existing tier-1 test:** it exits and reaps the caller inside `onSleep`, so `IsAlive` is false afterwards and that test is unaffected.
- **New test:** it uses `os.Getpid()`, which is always alive. Per the fixer's red-check, it failed with the guard disabled. It asserts the exit code, the message text and no renewals, starts, removals or spawns, and it is parallel-safe.
- **Windows `IsAncestor`:** the `Size` field is set with `unsafe.Sizeof`, the `err` shadowing is harmless, and the walk stops at pid 0 or a repeat. A pid missing from the snapshot gives `parents[current] == 0`, which ends the walk. `GOOS=windows go vet ./internal/proc` printed nothing.

Throwaway repositories created: none.

Tool calls: none.
