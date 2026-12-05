```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes against concrete inputs.

**Cases run**

- **`checkOrchAccount`, `callerInPane` nil** (any receiver other than `wireCLI`, such as tests): it goes to the inline `renewOrchAccount(strand, false, …)`, as before. Correct.
- **`checkOrchAccount`, `PanePID` 0** (pane absent or dead): `proc.IsAncestor(0)` returns false, so it goes inline. Correct. The only callers are the live-strand branches of `startOrch`, so the pid is non-zero in practice.
- **`checkOrchAccount`, in the pane, `startAccountCheck` returns nil**: no renewal, one warning, `""` returned. The default branch then reports already-running; the spawn-watcher branch spawns a watcher and reports spawned-watcher. Correct.
- **`checkOrchAccount`, in the pane, `startAccountCheck` returns an error**: a warning with the way forward, `""` returned, and the orch runs on unchecked. Not a swallowed failure, since the warning reports it. Correct.
- **`checkOrchAccount`, in the pane, single-target `lym beam start` whose bring-up exits within 30s**: `awaitExit` returns once the pid is gone. The move has then been reparented away from the pane tree, takes `start.lock` and relaunches; `RemoveStrand`'s descendant snapshot does not include it. Correct.
- **`checkOrchAccount`, in the pane, a caller that keeps running after `beamUp` releases `start.lock`**: wrong; see F1.
- **`checkOrchAccount` on Windows**: `IsAncestor` always returns false, so it goes inline and the original fault remains; see F2.
- **`startAccountMove(…, true)`**: the arguments end in `--on-failed-check`, and the error and log wording changed. Under `go test` it does nothing. Correct.
- **`StartAccountMove` wrapper**: delegates with false, so `lym claude account set` behaves as before. Correct.
- **`moveAccountCmd`**: the flag is a bool defaulting to false, so `moveAccount(!onFailedCheck)` keeps `always=true` for the existing caller. Correct.
- **`moveAccount(false)` cases:**
  - Strand not live after the wait: not-running. Correct.
  - Strand replaced meanwhile: the new strand is checked and left alone when it passes. Correct.
  - Check passes: already-running, no watcher spawned. Correct; the bring-up already spawned one when the watcher was dead.
  - Check fails: relaunch, then `spawnWatcher`. Correct.
  - Renewal errors: a warning becomes an error in the watch log and the orch runs on. Correct.
  - Relaunch fails after the old strand is removed: the error reaches only the watch log and no orch is left. This was already the case before the diff, on the path the diff reuses; noted, not raised.
- **Live watcher during the move**: `Tick` sees the strand gone, records `WatcherExit = "strand gone"` through the strand-bound save and exits (`internal/orchengine/watcher.go:274-276`). `moveAccount` then spawns a new watcher after the relaunch. Correct, unless the move dies first (F1).
- **`proc.IsAncestor` on Linux**: walks up from `Getppid`. `fields[1]` after the name is the ppid, and the walk ends at ppid 0. Correct.

**Findings**

**F1 — BLOCKING, design.** `internal/orchcli/moveaccount.go:176-185`, together with `awaitExit` at `:111-115`.

From the orch's pane, the detached move can still remove the strand while the bring-up that started it runs. It then kills itself and the bring-up, and no orch is left.

How it happens:
1. `awaitExit` gives up after `moveAccountWaitCap` (30s), and the move then takes `start.lock`.
2. `start.lock` is per worktree and `beamUp` releases it when it returns (`internal/orchcli/start.go:525-529`). The calling process keeps running:
   - `lym beam start --all` goes on to bring up each further owned beam (`internal/beamcli/start.go:23-46`), with the prime first (`:51`).
   - `BeamUpWorktree` callers (`internal/loomcli/pawlwiring.go:139`, `internal/battencli/cli.go:789`) carry on with their own verb.
3. At that point the move is still a child of the live bring-up, so it is inside the pane's process tree.
4. `RemoveStrand` → `killStrandPanes` snapshots `descendantClosurePIDs` of the pane (`internal/reedengine/strand.go:815`). That snapshot holds both the bring-up and the move.
5. `reapPaneChildren` → `reapPIDsBy` waits for each pid and then `proc.KillPID`s it (`internal/reedengine/lifecycle.go:1109-1124`). The move ends up force-killing itself inside `RemoveStrand`, before `relaunchStrand` launches the new session.

This is the reported fault again: no orch, and the bring-up dies with exit 137. Waiting only for the pid, with a cap, does not guarantee the move has left the pane tree.

**F2 — MEDIUM, design.** `internal/orchcli/cli.go:299`, wiring `proc.IsAncestor`.

On Windows `IsAncestor` is always false (`internal/proc/proc_windows.go:128-131`), so a bring-up in the orch's pane is never recognised. It renews inline, and the fault the change fixes remains there. Reed does run panes on Windows (`internal/reedengine/proctree_windows.go`), and `reapPIDsBy` kills the pane's descendant closure, which includes the in-pane bring-up. Nothing in the help text or the warnings says the fix covers Linux only.

Tool calls:
1. Read `internal/orchengine/watcher.go:274-303`. My context ended at line 274, before the watcher's handling of a gone strand, which the move-pending case depends on.

No throwaway repositories created.
