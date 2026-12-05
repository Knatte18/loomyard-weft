---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/orchengine/restart_test.go#TestWatcher_ExitedSessionRelaunchesTheOrch
    summary: No test pins that an exited strand of a beam another machine owns is stopped instead of relaunched, so dropping or reordering the ownerTick call in strandNotLive passes every test.
    fix: "Add a row to TestWatcher_ExitedSessionRelaunchesTheOrch, for example AnExitedStrandOfABeamOwnedElsewhereIsStoppedNotRelaunched, with uptime time.Hour and a new owner field. Before the second Tick, when the row sets it, call e.w.WatchOwner(OwnerWatch{Read: func() (string, bool, error) { return \"there\", true, nil }, Stop: func(guid string) error { stops = append(stops, guid); return nil }}), as TestWatcher_EndsTheProcessesAndStopsTheOrchOfABeamOwnedElsewhere in internal/orchengine/watcher_owner_test.go does; restartEnv embeds *watchEnv, so e.w is that watcher. Assert done is true, e.calls is empty (no \"exited\"), stops holds the state's strand, and WatcherExit is \"owned by machine there\". Unverified: the strand id after newRestartEnv's first tick, which the owner tests read as s1; take it from e.state().Strand instead of a literal."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/orchengine/restart.go#strandNotLive
    summary: When the exit relaunch is dropped because its strand was replaced or removed under start.lock, strandNotLive still logs that the session is relaunched, naming the persisted strand as the new one, though nothing launched.
    fix: "In strandNotLive, after next, err := w.restart.Exited(st) succeeds, log the relaunch Info line only when next.Strand != st.Strand. When they are equal, log at Info that the relaunch was dropped since its strand was replaced or removed, with strandGUID st.Strand, and return false, nil as now, so the next tick reads the strand down and ends the watcher. restartForWatcher in internal/orchcli/watch.go returns the persisted state with a nil error on that drop, and a real relaunch saves a new strand through ResetForFreshLaunch, so the strand comparison tells the two apart."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/orchengine/prompt_test.go#TestRenderPointers_OneLineNamingTheirPaths
    summary: The two new exit-relaunch rows assert the static stencil prose `lym area stop`, which the test-economy rule forbids; only the beam slug's fill and the prime's missing beam clause are behaviour.
    fix: "In TestRenderPointers_OneLineNamingTheirPaths, drop \"`lym area stop`\" from the want lists of the rows \"exit relaunch of a beam's orch\" and \"exit relaunch of the prime's orch\", keeping \"`lym beam stop payments`\" in the beam row and the prime row's render with an empty want list. Keep the separate check that RenderExitRelaunchNote(dir, \"\") contains no \"lym beam stop\". Unverified: that the test still fails once the code it covers is broken; the beam row still fails when the slug is not filled, and the separate check still fails when the empty optional marker renders the beam clause."
---

### [MEDIUM] The owner check before an exit relaunch has no test

**Location:** `internal/orchengine/restart_test.go#TestWatcher_ExitedSessionRelaunchesTheOrch`
**Issue:** `strandNotLive` (`internal/orchengine/restart.go:104`) runs `ownerTick` before the relaunch, so a beam another machine now owns is stopped rather than relaunched here.
Both tests in `internal/orchengine/watcher_owner_test.go` drive a live strand, and the new table test carries no owner row.
Moving the call after `w.restart.Exited(st)` or dropping it passes every test, and the break starts a second orch for a beam on a machine that does not own it.

### [LOW] A dropped exit relaunch is logged as a relaunch

**Location:** `internal/orchengine/restart.go#strandNotLive`
**Issue:** `restartForWatcher` (`internal/orchcli/watch.go:226-228`) returns the persisted state and no error when its strand was replaced or removed meanwhile, as when `lym beam stop` removes the strand under `start.lock` while the watcher waits for it.
`strandNotLive` then logs "the orch's session ended in its pane and is relaunched from its last handoff" with the persisted strand as the new one.
The watcher's outcome is right, since the next tick reads the strand down, but the log tells the operator an orch was relaunched when none was.

### [LOW] New render rows assert static stencil prose

**Location:** `internal/orchengine/prompt_test.go#TestRenderPointers_OneLineNamingTheirPaths`
**Issue:** Both new rows want "`lym area stop`", fixed text of `orch-template-exit-relaunch.md` that no marker or branch produces.
The rubric's test economy names a new assertion on a stencil's static prose as a finding.
The slug fill in the beam row and the no-beam-clause check on the prime's note are the behaviour worth pinning, and they stay.

## Rejected

- code-correctness finding 2, an exit relaunch during a live hub pause: `settledWithoutInterrupt` (`internal/orchengine/pause.go:184`) leaves any session launched under a pause entry alone by design, as it does for a `lym beam start` under a pause, so a relaunched orch running then is the design's accepted state rather than a defect of this diff.
- Handler check, the beam's stop button as unrequested scope: the amended entry makes the beam's stop button the way to end a beam, and the button did not exist; adding it is what the entry requires, and the change description says so.
- Handler check, a Windows pane back at its shell: `engineAliveIDs` (`internal/reedengine/apply.go:47`) skips the shell-only rule on Windows, so such a pane reads live and is never relaunched there. That reading predates the diff, and nothing in the diff or its description claims Windows coverage, so it is no finding against this change.
- Handler check, `lym area stop` ending the orch's process before the watcher: `stop` in `internal/areacli/stop.go` ends the run records and then stops every scope of the area, so a relaunch that slips in between ends with the scopes, and the hub still stops.
