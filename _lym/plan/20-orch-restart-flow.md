# Card 20 — orch-restart-flow

**Create:**
- `plan:internal/orchengine#TestWatcher_RestartFlow` -> `func TestWatcher_RestartFlow(t *testing.T)`

**Uses:**
- `internal/orchengine#newWatchEnv`
- `plan:internal/orchengine#watchEnv.withRestarts`
- `plan:internal/orchengine#watchEnv.withCompaction`
- `internal/orchengine#restartEnv.stopOnLimit`
- `internal/orchengine#LoadState`

**After:**
- `17-orch-rig`

**Intent:**
Add the watcher's `tier0` restart flow over the rig (D4): a watcher rebuilt mid-cycle, and an orch the watcher restarts.

`TestWatcher_RestartFlow` goes in `internal/orchengine/watcher_test.go`, a table whose rows are:
- a watcher rebuilt in each cycle phase, from the state it saved: idle after a resume timeout starts no cycle; a landed injection is not sent twice; an unlanded one is resent once; clearing clears once and counts once; a soft handoff resends the soft stencil; compacting retypes only on idle with no boundary and types nothing once the boundary was read; a reload step retypes only the unconfirmed step;
- an orch the watcher restarts, over `withRestarts`: a usage-limit switch (through `restartEnv.stopOnLimit`, as `TestWatcher_UsageLimitSwitchRestartsTheOrch` drives it today), an exited session, a refused resume that starts the orch fresh, and a tenting change of an idle orch.
Each row asserts the restarts the rig records, the saved state read with `LoadState`, and the sends `fakeCreel` records; it asserts no unexported field.
It holds the cases of the `TestWatcher_Restart…`, `TestWatcher_ReloadRestart…` and `TestCompact_Restart…` tests and of `restart_test.go`'s four tests, so card 21 may delete each one whose rule a row here holds; `TestWatcher_RefusedResumeStartsTheOrchFresh` carries `//testtiming:keep` and folds only where this test's keep reason names what it pins (D5).
It runs in about 0.4 seconds of one `tier0` run.
