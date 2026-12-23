```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff, stepping one concrete case through each changed function and branch.

**Functions and branches, with the case run**

`reedengine/pausedwindow.go`
- `OpenPausedWindow`
  - Session down after a server restart, `reed.json` with stale pane ids: `errReviveFirst` comes back unwrapped, earlier worktrees get their sessions with no strand launch, and the step reruns. `upLocked` clears the bindings and saves before `LoadState` reads them. Correct.
  - Session already up through another worktree's `Revive`: its `upLocked` already cleared and saved the bindings. Correct.
  - `hasSession`, `upLocked`, `LoadState` or probe fails: returns `false` and the error. Correct.
  - Boot succeeds but the window creation fails: the retry sees the session up and passes `takeViewer=false`. See F4.
- `pausedWindowNeededLocked`: nil state, strand with an empty pane id, dead pane, live pane, already marked window, each listing failing. Correct.
- `createPausedWindowLocked`: no shell window listed gives the fallback placement. A failed select is logged only, as documented. A state with no recorded shell pane is F5.

`reedengine`, other files
- `viewerOnUntouchedShellLocked`: empty shell window, viewer elsewhere, tty read fails, stat fails; all leave the viewer. Correct.
- `terminalInputUntouched` (Linux): new pts with equal times gives true, a later read gives false, an empty path gives an error. The live `/dev/pts` times in context match this. Correct. The Windows version always gives false. Correct.
- `openOwnWindowLocked`: Focus, KeepViewer, follow off and overview displays. Correct for a viewer on the shell; a viewer on the paused window is F1.
- `createCommandWindowLocked` and `OpenWindowIn`: empty `dir`, refused window, window already gone, read-back mismatch. Same results as before the extraction. Correct.

`reedcli`, `beamcli`, `battencli`
- `RestorePausedWorktree`: wiring failure, open failure, nothing needed. Correct.
- `closeParkedRun`: same behaviour as the old closure. Correct.
- `restorePausedRun`: missing pair returns an error and is retried. A terminal window failure is logged and swallowed as documented. The dropped "nothing opened" answer is F2.
- `ReopenRunWindow`: no status, undecodable status, client attached, run not yet past Open-Window. Correct. It takes the in-process branch, so the host's network gate is untouched.

`dobbyengine`
- `awaitsLift`: parked, ended, cancelling, owned elsewhere, adopt-held and driver-locked runs are all left out. Correct.
- `restorePausedRuns`: nil seam, no runs, one failure then success, pause lifted between ticks. Correct within one process; F2 and F3 are the exceptions.
- `Run` and `tick`: a listing error or an earlier step's error returns before the owed flag is cleared, so the restore stays owed. Correct. A hub-wide pause does not hold the catch-up, which carries no gate of its own by design (`internal/beamcli/dobbydeps.go`, the comment above `HubCatchUp`).

`pauserecord` and `tendercli`
- `WaitUncovered`: changed reason on the same entry, new entry, unreadable record, cancelled context, `NotifyChanges` off. Correct.
- `heldLine`: with and without `LymReason`, hub and slug scope. Correct.
- `heldCmd`: cwd, resolve and geometry failures, no entry, cancelled wait. Correct.

`claudeengine`
- Launch, resume and open lines, both dialects, with and without an account. Correct.

**Findings**

F1. LOW, design. Location: `internal/reedengine/spawn.go:343`
- Summary: a viewer on the `paused` window can end up on the empty shell while an agent is live.
- Case: a restored session has its viewer on `paused`, and the pause lifts. A `KeepViewer` strand, or any strand with follow off, opens before `lym tender held` polls again (up to 5 seconds).
  - The viewer is not on the shell, so the new window does not take them.
  - `paused` then closes. By my reading of tmux it falls back to the last window, the shell; I did not run this.
  - Nothing moves the viewer until another agent window opens.
- Reach: booted sessions start with follow on, so an ordinary agent takes the viewer. This needs `--focus=false` or follow turned off.
- Evidence: `internal/reedengine/spawn.go:343`, `internal/reedengine/selvagepane.go:273-276`, `holdPollCeiling` in `internal/pauserecord/hold.go`.
- Fix: also take a viewer who stands on the window marked `@lym_paused`.

F2. LOW, design. Location: `internal/dobbyengine/pausedruns.go:44`
- Summary: the dobby logs `restore paused <slug>` when nothing was restored.
- Case: the dobby restarts while tmux stays up. `RestorePausedWorktree` returns `(false, nil)` for a session with a live strand, `restorePausedRun` returns nil, and the log line is written for every covered run.
- Evidence: `internal/beamcli/dobbysessions.go:36-39`, `internal/dobbyengine/pausedruns.go:43-44`.
- Fix: have `Deps.RestorePaused` return `(bool, error)` and log only when it is true.

F3. LOW, design. Location: `internal/dobbyengine/loop.go:369`
- Summary: a re-exec drops restores that are still owed.
- Case: a fresh start waits on the catch-up, or a restore failed and sits in `pausedToRestore`. The dobby then re-execs onto a new binary. Both fields live only in memory and the re-exec sets `pausedRestoreOwed` to false, so those runs never get their window.
- This contradicts "A failed restore is retried on the next tick, until it succeeds or the pause lifts" in `internal/dobbyengine/doc.go`.
- Evidence: `internal/dobbyengine/loop.go:369` and `628-632`, `internal/dobbyengine/pausedruns.go:46`. `recordStart` keeps an owed catch-up across a re-exec, but nothing does so for the restore.
- Fix: keep the owed restore in the state record until it is done, or restore after a re-exec too, since the call leaves a live session alone.

F4. NIT, design. Location: `internal/reedengine/pausedwindow.go:51`
- Summary: when the boot succeeds but the window creation fails, the retry may open `paused` without showing it.
- Case: the second call has `up=true`, so only the untouched-shell check can move the viewer. That check is always false on Windows, and false on Linux for a shell that queries its terminal at startup.
- The same holds for a session an earlier `Revive` booted.
- Evidence: `internal/reedengine/pausedwindow.go:51,101`, `internal/reedengine/terminalinput_windows.go:6`.

F5. NIT, design. Location: `internal/reedengine/selvagepane.go:277`
- Summary: the tty read can target an empty pane id.
- Case: `createPausedWindowLocked` gets its shell window from `tmux.shellWindow`, which falls back to the window marker when `SelvagePaneID` is empty. `display-message -t ""` then resolves to tmux's default target, possibly another session's pane. The other caller uses `shellWindowOf`, which never returns a window without a recorded pane.
- Evidence: `internal/reedengine/windowtarget.go` (`shellWindow`), `internal/reedengine/pausedwindow.go:91,101`.
- Fix: return false when `st` is nil or `st.SelvagePaneID` is empty.

**Tool calls** (no throwaway repository created)
1. `catchupwait.go` and the dobby verb in `beamcli/cli.go`: the step that gates the restore was not in context.
2. Platform-suffixed files in `reedengine`: to check whether the Linux/Windows file pair breaks another build. `proctree_*` already has the same pair.
3. `battencli/dobbyreads.go` and `commandDeps`: how `RunView` is filled and how the window command runs were not in context.
4. Gate exemptions and `NetworkContext`: whether a hub-wide pause blocks the dobby's catch-up was not in context.
5. `CatchUp` and `HubCatchUp`: the network calls ahead of the restore were not in context.
6. `hubDobbyDepsStarting` and `pullBolt`: which context the dobby's catch-up carries was not in context.
