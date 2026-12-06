```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function, branch and error path the diff changes against concrete inputs.

**Cases run**

- `internal/reedcli/watchdog.go:831-835`, the default path (`c.watchdogSinkDir == nil`, as every production `reedCLI` has it): it calls `logger.SetDurableSinkDir(HubLogsDir(hub))` before taking the lock, as before. Correct.
- The same lines with the seam `func(string){}`, as `TestWatchdogDaemon` uses it: no sink is armed, and lock, timing and loop run unchanged. Correct.
- The same lines with an unusable hub path (`TestWatchdogCmd_FailsOnAnUnusableLockPath`): nil seam, so the sink points at the bad path. `TryAcquireWriteLock` errors, `logger.Error` runs and the error envelope is written. The test resets the sink at cleanup. Correct.
- `internal/reedengine/strand.go:542` `logColdAddAttribution(false)`: returns, nothing logged. Correct.
- The same function with `true`: Info line carrying `socket` and `session`, the same line and fields the inline code had. The call site at `strand.go:591` is unchanged in order. Correct.
- `reedcli/watchdog_integration_test.go` `listingLog`:
  - `lastAt` on an empty log would panic, but it is only called after `count() >= watchdogBackedOffCalls`.
  - `daemonErr` is written before `close(finished)` and read only after `<-finished`, so there is no race.
  - Cleanup order is LIFO: cancel and wait for the daemon, then the prime `Down`, then `KillOnCleanup`.
  - Correct.
- `ReEntryReReadsFlippedConfig` with the prime session already down: `enterSession` (`watchdog.go:337-375`) resolves the worktree and config off disk and never needs a live session. Correct.
- `BootSignalWakesBackedOffDiscovery`, deadline arithmetic: (2^4−1)×150 ms = 2.25 s after the 5th listing. The old values gave (2^5−1)×100 ms = 3.1 s. The pair engine's whole boot (resolve, config load, `Up`) runs inside that window. If a listing beyond the 5th lands first, `lastAt` only tightens the bound, so no false pass. A slow boot gives a false fail: finding 1.
- `smoke_debuglog_test.go` `waitForFreshLog` with only the fakes present: it returns false at the deadline, because names with the `fake-` prefix are excluded. Correct.
- `smoke_debuglog_test.go`, the child env: `LYM_REED_DEBUG=2` reaches the child `lym` through `RunWithEnv`'s `extraEnv`. The child expands it through `template_posix.yaml:5` `${env:LYM_REED_DEBUG:-0}`. `KillOnCleanup` is registered before the error check, so a failed `up` still leaves no server. Correct.
- `smoke_lifecycle_test.go` `TestSmokeSessionReconcile`, step by step:
  - foreign split, then `up`: exactly Selvage remains.
  - Second split, then `add`: the strand pane is not the foreign pane, the session holds 2 panes, and the foreign pid ends.
  - Scrub, then `up`: 1 pane remains, which also reaps the earlier step's strand pane.
  - `if-absent` counts are taken relative to `before`.
  - The detached remove checks only that the keeper is live.
  - Each step reads the state its predecessor left. Correct.
- `smoke_selvage_keepalive_test.go` Ctrl-C step: it types `echo SURVI""VED`, whose echoed text cannot match `SURVIVED`, so only the shell's output satisfies the poll. Correct.
- `smoke_staterecovery_test.go` `TestSmokeOrphanSession` order: refusals in the renamed and copied worktrees, then the prime remove with copied state (victim pane kept), then `down` in the copied worktree (abandoned session reported, not killed), then kill-session and `resume` in the renamed worktree. Each step's preconditions hold from the previous one. Correct.
- `smoke_teardown_test.go`, merged cycle: `serverPID` is captured before the remove, the subtree is taken after the remove and before `down`. Correct.
- `bindings_integration_test.go` `recorderScript`:
  - The `mv` makes a record whole, so a partial read is impossible.
  - `$2 = button` exits 3, and the state jobs exit 0 before recording.
  - `click()` with a zero `lastClick` gets a negative wait, so it does not sleep.
  - The Alt steps wrap past `hidden` in both directions.
  - Correct.
- `lifecycle_integration_test.go` `TestDown_EndsTheServer...`, the second `Down` after its own session is gone: `kill-session` is ignored, `list-sessions` comes back empty, so `EndedServer` is true and the stop is written (`lifecycle.go:911-925`). Correct.
- `lifecycleplan_test.go` `downEngine`: the dead pane (`pane_dead`=1) is never reaped, and the sibling listing keeps the server. Correct.
- `ownwindow_test.go` `TestKillStrandPanes`, the "pane outside the session" row: no read, select or kill. Correct.
- `ownwindowplan_test.go`, `windoworderplan_test.go`, `strandplan_test.go`, `attachplan_test.go`, `bindingsplan_oplock_test.go`: each row's expected value is a literal, and I traced each against the code's stated rule. Correct.
- `windoworder_integration_test.go`, the relaunch: `-a` after the old window puts the new window at old index + 1; the old window is then killed. Correct.
- `window_integration_test.go`: the parallel `Closes...` subtests run after the serial steps, on the op-locked engine. Correct.
- `tmuxconf_integration_test.go` `TestGuardBootSessionLocked`: the live identity makes the guard a non-candidate, so the marker stays unset; identity `"0 0"` makes it a candidate, so the marker reads yes. Correct.

**Findings**

1. LOW, design, `internal/reedcli/watchdog_integration_test.go:104-107` and `:354-363`. The window in which the boot signal must be seen shrank from 3.1 s to 2.25 s (base 150 ms, 5 calls). The pair session's whole boot runs inside that window, so a slow boot under load fails the test even when the signal works. The evidence is `unsignalledCycleAt := listings.lastAt().Add((1<<(watchdogBackedOffCalls-1) - 1) * watchdogSignalTestBase)`, followed by `watchdogIntegrationEngine(t, pair)` before `waitForCondition(t, time.Until(unsignalledCycleAt), …)`.

No other function, branch or error path the diff changes gave a wrong result, a swallowed error or an inconsistent state.

I created no throwaway repository.

Tool calls:
- Read `internal/reedcli/watchdog.go:800-880` and `enterSession`: the context lacked `RunE`'s surroundings past the hunk, and whether `enterSession` needs a live session.
- Read `newOwnServerEngine` and `Engine.Down` in `lifecycle.go`: the context lacked the engine fixture and `Down`'s path when its own session is already gone.
