```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through a concrete case and found no correctness defect.

**Per function or branch: the case I ran, and the result**

1. **`Engine.reapTimeout` set in `NewOver`** (`internal/reedengine/lock.go:132`).
   - Case: `New` goes through `NewOver`, so every engine `New` builds gets 15 s.
   - Case: the field stays zero only in hand-built `&Engine{...}` literals: `segmentcolor_test.go:30`, `panebin_test.go:292` and `overlay.go:278`. None of them reaches a teardown that reads `e.reapTimeout`. `reapSessionVia` takes its timeout as a parameter and defaults zero to `reapExitTimeout` (`overlay.go:264-266`).
   - Correct.
2. **`Down` calling `reapPaneChildren(panePIDs, e.reapTimeout)`** (`lifecycle.go:1005`).
   - Production case: 15 s, same as before.
   - Test case: 3 s. The deadline is shared between the snapshot reap and the late-member reap (`lifecycle.go:1150-1163`). The immune bash survives to the deadline and is SIGKILLed. The late pass then runs with an expired deadline and SIGKILLs the late child at once.
   - Correct.
3. **`ensureServerGoneLocked` calling `waitProcessExit(serverPID, e.reapTimeout)`** (`lifecycle.go:1123`).
   - Case: a 3 s timeout and a server slow to exit. It falls through to `reapSocketProcesses`, which SIGKILLs the server and then waits up to 3 s.
   - Case: `serverPID` is 0. `waitProcessExit` returns nil at once.
   - Correct.
4. **`reapSocketProcesses` calling `waitServerProcessesGone(e.reapTimeout)`** (`lifecycle.go:1215`).
   - Case: processes still remain after SIGKILL. It returns an error naming the timeout actually used.
   - Correct.
5. **`EndStrandProcess`, `ReplaceStrand`, `reclaimDeadNameLocked` and `RemoveStrand`** (`hold.go:60`, `replace.go:104`, `strand.go:290`, `strand.go:890`).
   - Each only swaps the constant for the field. Every one is an `*Engine` method, so the field is set through `New`.
   - Correct.
6. **`TestDown_ForceKillsHangupImmunePaneChildren` payload** (`downforcekill_integration_test.go:51`).
   - The trap is installed before `ready` is written, so the test's snapshot and Down's both include the immune bash with its handler armed.
   - `kill-session` hangs up the pty, and SIGHUP reaches the foreground process group, which holds the outer `sleep`, the immune bash and its first `sleep`. That happens after Down's snapshot (`lifecycle.go:962` comes before `:969`), so the late child can only be forked after the snapshot.
   - The handler sets HUP to ignore before it forks, so the late child inherits the ignore and stays in the pane shell's session. `sessionMemberPIDs` (`proctree_linux.go:78-104`) finds it by session id.
   - Case: break the force-kill. The immune bash stays alive, so the `IsAlive` check on `pids` fails.
   - Case: break the late reap. The late child stays alive, so the `IsAlive(latePID)` check fails.
   - Case: SIGHUP never reaches the payload. No late file exists, so `t.Fatalf` fires.
   - Correct.
7. **`proc.IsAlive` in place of `processGone`** (`proc_linux.go:19-25` against reedcli `smoke_procalive_linux_test.go`).
   - Both are signal-0 probes and both count a zombie as alive. They differ only on EPERM, which cannot happen for the test's own-user pids.
   - Correct.
8. **The test's own `pids` from `paneProcessTreePIDsLocked`, taken outside the op lock** (`downforcekill_integration_test.go:71`).
   - Case: the test is single-threaded and no other caller touches the engine, so the read is not racy.
   - Correct as code. Whether this set is independent of the code under test is the tests lens's question.
9. **`TestSmokeTeardown` `newHub` closure** (`smoke_teardown_test.go:43-54`).
   - Case: cleanups run in reverse order of registration. `down` runs first, then the tmux kill, then `deferHubRelease`, the same order as before for each hub.
   - Case: the steps no longer chain through `if !t.Run(...) { return }`. With `t.Parallel`, `t.Run` would have returned at once anyway, so the chaining had no effect.
   - Correct.
10. **`TestSmokeStatusStrandAcrossDriverSeeds` scenarios now parallel** (`smoke_drivingsurface_test.go`).
    - Case: `waitForFixtureProcessesToExit` scans `filepath.Dir(t.TempDir())`, which is unique to each subtest (`smoke_helpers_test.go:337`). One scenario's cleanup therefore kills no sibling's processes.
    - `killGoDriver` and `findWatchdogPIDs` are scoped to each worktree or hub. `exe` is shared read-only.
    - Correct.

**Findings**

None in this lens.

**Tool calls**

1. `grep` of `sessionMemberPIDs` in `internal/reedengine/proctree_linux.go`: the manifest named its use in `reapPaneChildren` but not its body, which decides whether the late child is found.
2. `grep` of `waitForFixtureProcessesToExit` in `internal/loomcli/smoke_helpers_test.go`: I needed its scan root to tell whether parallel scenarios can kill each other's processes, and the manifest lacked its body.
