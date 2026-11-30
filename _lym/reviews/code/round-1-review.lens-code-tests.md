```yaml
lens: code-tests
outcome: reported
```

Restating the task: the code-tests lens. For each behaviour the diff adds or changes, I name the test that would fail if it broke.

**Per behaviour, the test that pins it**

1. **`New` sets `reapTimeout` to `reapExitTimeout`, so production keeps its 15 s graceful window.** Covered only indirectly.
   - If the field were zero, `ensureServerGoneLocked` would wait 0 s. `waitServerProcessesGone(0)` would then return an error while the server is still exiting, so `Down` would return `serverErr`.
   - The reedcli `TestSmokeTeardown` steps that `run(t, prime, "down")` would most likely fail on that.
   - No test pins the 15 s value or the graceful-before-force order. Before the diff it was a constant, so this is no new gap.
2. **`Down`, `ensureServerGoneLocked`, `reapSocketProcesses`, `RemoveStrand`, `ReplaceStrand`, `EndStrandProcess` and `reclaimDeadNameLocked` read `e.reapTimeout`.** The swap is mechanical, and the default-path behaviour is the one existing tests already cover:
   - `TestSmokeTeardown/DownReapsPaneChildProcesses`, `DownLeavesNoTmuxOnSocket` and `RemoveReapsRemovedPaneChildProcesses`.
   - Only `Down` is run with a non-default value, in `TestDown_ForceKillsHangupImmunePaneChildren`. No test would fail if `Down` read the constant instead; that test would only run 15 s slower. This is a test seam, not a behaviour anything relies on, so no finding.
3. **`Down` force-kills a snapshotted descendant that survives the hangup.** Pinned by `TestDown_ForceKillsHangupImmunePaneChildren` (`internal/reedengine/downforcekill_integration_test.go:79-83`).
   - The immune bash catches HUP and only SIGKILL ends it, so a `reapPIDsBy` without `KillPID` leaves it alive and the test fails.
   - Weakness: the pids it checks come from the code under test. See finding 1.
4. **`Down` reaps a session member forked after its snapshot.** Pinned by the same test, `downforcekill_integration_test.go:84-94`.
   - The late child ignores HUP, so a broken second `reapPIDsBy(late, …)` leaves it alive.
   - Its premise that the child forks after the snapshot is no longer asserted. See finding 2.
5. **`TestSmokeTeardown` steps and `TestSmokeStatusStrandAcrossDriverSeeds` scenarios run in parallel on their own hubs.** These are test-structure changes with no production behaviour, so they need no test.
6. **The removed reedcli step `DownForceKillsSighupImmunePaneChildren`.** `reed down` reaches engine `Down`, so item 3 covers the engine behaviour. The CLI-level coverage of this path is gone, and every CLI step left uses payloads that die to tmux's hangup.

**Findings**

1. **MEDIUM, design (test economy: tautological expected set).**
   - Location: `internal/reedengine/downforcekill_integration_test.go:71`, `pids := e.paneProcessTreePIDsLocked()`.
   - Summary: the set of pids the test asserts gone comes from the engine's own snapshot code, which `Down` also uses (`internal/reedengine/lifecycle.go:962`, `1103-1105`). If `descendantClosurePIDs` or `sessionReapRootsLocked` missed the immune shell, both the test's list and `Down`'s snapshot would miss it, and no assertion would name that pid.
   - The removed reedcli step built the set independently with `paneProcessTree`, which uses tmux `list-panes` plus `linuxDescendantClosure` (`internal/reedcli/smoke_test.go:314-338`).
   - Fix: take an independent value. The payload writes the immune shell's `$$` into the ready file, and the test asserts that pid gone after `Down`, beside or instead of the engine-derived set.
2. **MEDIUM, design (loosened check without a `Loosened-Check:` trailer).**
   - Location: `internal/reedengine/downforcekill_integration_test.go:71-76`.
   - Summary: the removed step asserted before `down` that the late child had not yet forked (removed `internal/reedcli/smoke_teardown_test.go` lines 127-129, `t.Fatalf("late child already forked before down; want it forked after down's snapshot")`). The new test has no counterpart, although its doc comment still claims "The late child starts after Down's snapshot of the pane subtrees" (`:37`).
   - None of the range's commits (`64ec72c01`, `fa7757f3e`, `1ba79256f`) carries a `Loosened-Check:` trailer.
   - Fix: restore the pre-`Down` check `os.Stat(lateFile)` returns not-exist, after the ready wait and before `e.Down()`.

**Tool calls:** none; my inherited context held everything this lens needed.
