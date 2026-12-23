---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/dobbyengine/pausedruns.go:46
    summary: "The restore is owed for one tick in memory only, so a paused run that is unlisted or adopt-held on that tick, or still owed when the dobby re-execs, never gets its window back."
    fix: "In `internal/dobbyengine`, replace the fields `pausedRestoreOwed` and `pausedToRestore` (`loop.go`, set in `Run` and declared in `daemon`) with one map `pausedSettled map[string]bool` of the slugs whose restore succeeded in this process. In `restorePausedRuns`, call `Deps.RestorePaused` for each run that `awaitsLift` accepts, whose `RunView.PausedSince` is non-zero and before `d.started`, and whose slug is not in the map; add the slug on success and leave it out on failure, keeping the `pausedRestores` episode log. This also covers a re-exec, where a session with a live strand or an open paused window is left alone. `PausedSince` is filled by `statusRunView` in `internal/battencli/runviewstatus.go`, and `d.started` is set in `Run`. One effect to state: a re-exec also restores a paused run whose session was taken down by hand. Update the field comments, the paused-runs bullets in `internal/dobbyengine/doc.go` (`once`, `a re-exec restores none`), the doc comments in `pausedruns.go`, and the line `not after a re-exec` in `_lym/landing/summary.md`. In the `a fresh start restores each paused run once` subtest of `parked_test.go`, set `h.d.started` to the harness clock's time and give the rows a `PausedSince` before it; expect the `later` row, paused before the start and listed late, to be restored, and add one row paused after the start that is not. Drop the first tick's `none owed, as after a re-exec` assertion, which no longer describes the code. Unverified: that the changed subtest still fails once the restore is broken."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/spawn.go:343
    summary: "A viewer on the paused window is not taken by a --focus=false agent (or any agent with follow off) that opens before `lym tender held` sees the lift, so when that window closes the viewer can land on the empty shell beside a live agent."
    fix: "In `openOwnWindowLocked`, let an agent window also take the viewer when the session's current window carries `@lym_paused`. Add an unexported helper in `internal/reedengine/pausedwindow.go` that reads `#{@lym_paused}` with `display-message -p -t exactSessionWindowTarget(e.SessionName())`, reports whether it is `1`, and logs a failed read and reports false; add it to the `selectNew` expression after `viewerOnUntouchedShellLocked`. State the paused window beside the shell window in the doc comment of `openOwnWindowLocked`, the Focus section of `internal/reedengine/doc.go` and the `KeepViewer` comment in `render/types.go`. Unverified: which window tmux selects when the paused window closes (read as the last visited one, the shell), and what the scripted tmux in `testOpenOwnWindowLocked` answers for the new format."
  - id: F3
    severity: LOW
    class: design
    origin: handler
    location: internal/reedengine/pausedwindow.go:101
    summary: "The paused window is selected only when this call booted the session or the untouched-shell check answers yes, so a session an earlier worktree's revival booted stays on the empty shell on Windows and wherever the shell queries its terminal at startup."
    fix: "In `OpenPausedWindow`, also pass `takeViewer` as true when no client is attached to the session: nobody can then be watching or typing in the shell, and the terminal that opens next attaches to the current window. Read it with `e.ClientAttached()` (`internal/reedengine/attach.go`), which takes no lock and so may run under the op lock; on an error log a Warn and keep today's two conditions. Extend the last line of the `OpenPausedWindow` doc comment and the `createPausedWindowLocked` comment with the case. No new test is needed."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/dobbyengine/pausedruns.go:44
    summary: "The dobby logs `restore paused <slug>` for a run whose session was live and left alone, so its log claims restores that did not happen."
    fix: "Change `Deps.RestorePaused` in `internal/dobbyengine/loop.go` to return `(restored bool, err error)` and document the bool. In `restorePausedRuns`, write the `restore paused` log line only when it is true. Return `RestorePausedWorktree`'s bool from `restorePausedRun` in `internal/beamcli/dobbysessions.go`, and return true from the stand-in in the restore subtest of `internal/dobbyengine/parked_test.go`."
  - id: F5
    severity: LOW
    class: decision
    origin: handler
    location: internal/shuttleengine/claudeengine/accountregistry.go:293
    summary: "`lym claude run` and `lym claude login` start a Claude session without SCRIBE_NO_SESSION_REMINDER, while the goal and the change description say every Claude session lym starts carries it."
    fix: "Leave the code in place and defer the choice to the run's parent. Either accept the exception: the operator's own session gets no skill list from lym, so scribe's reminder is still useful there, and the third section of `_lym/landing/summary.md` then names `lym claude run` and `lym claude login` as left out. Or follow the goal's words: add `noScribeReminderEnvKey` with the value `noScribeReminder` to the `Env` map that `OperatorLaunch` returns, which silences the reminder in the operator's own sessions too."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:52
    summary: "The change description does not name the two changed tests the latest verify call left unrun."
    fix: "In the `To check by hand` section of `_lym/landing/summary.md`, name both tests as not run by the last check, each with its call: `TestWindowsAndLayout_RealTmux` with `lym gate test --tier 2 ./internal/reedengine -- -run '^(TestWindowsAndLayout_RealTmux)$'`, and `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` with `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'`. Both passed when this review ran them on e9ed36ca7; run them again after the fixes."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttlecli/run.go:135
    summary: "Two refusals and two function comments still say a keep-viewer strand never moves the viewer, which is no longer true on the untouched shell window."
    fix: "In the `--anchor hidden` refusal at `internal/shuttlecli/run.go:135`, say that --focus=false keeps a viewer who watches another window, and change the literal in `internal/shuttlecli/cli_test.go:132` and the comment at line 525 to match. In `internal/shuttleengine/spec.go:297`, change `to leave the viewer where it is` the same way; no test under `internal` holds that text. In `internal/reedengine/ownwindow.go`, reword the comments of `newAgentWindowSelected` and `newAgentWindowTakesViewerLocked` to say they answer from the display and the follow state alone. Unverified: that the changed literal's test still fails once the refusal is broken."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/pauserecord/hold.go:40
    summary: "The comments of `Waiter.Notify` and `heldLine` still describe one line written when the wait starts, though NotifyChanges sends later lines through both."
    fix: "In `internal/pauserecord/hold.go`, say that `Notify` receives each line a wait writes, and that `heldLine` renders the line a wait writes for its covering entry."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1135
    summary: "The overview's tender entry omits `lym tender held` from its verb list, and its Open-Window text names a resume as the only case that opens the terminal window again."
    fix: "In `docs/overview.md`, add `lym tender held` to the verb list at line 1135. At line 2303, say that a restore of a paused run at a hub start runs the Open-Window command again too, under the same conditions as a resume."
---

The diff builds all three goal points, and nothing in it is unrequested.
I found no path by which the restore starts an agent: it boots the session through `upLocked`, which launches no strand, and earlier worktrees come back through `Revive`, which does the same.
I ran the two changed tests that the last verify call left out, and both passed on `e9ed36ca7`.

### [MEDIUM] The restore of a paused run is a single shot

**Location:** `internal/dobbyengine/pausedruns.go:46`

**Issue:** `restorePausedRuns` clears `pausedRestoreOwed` after its first pass and remembers only restores that failed.
Three cases then lose their window for good, though the goal gives it to each paused or held run:

- A run whose records do not read is left out of that tick's listing (`internal/battencli/dobbyreads.go:399`) and is listed again later.
- A run under both an operator's hold and an adopt hold is skipped by `awaitsLift`, and stays skipped after the adopt clears.
- A restore still owed, because the catch-up waits on origin or an earlier try failed, is dropped by a re-exec (`loop.go:369`). `doc.go` promises a retry "until it succeeds or the pause lifts".

### [LOW] A viewer on the paused window can fall back to the empty shell

**Location:** `internal/reedengine/spawn.go:343`

**Issue:** `lym tender held` polls up to five seconds apart, so the paused window can outlive the lift.
A strand started with `--focus=false`, or any strand while follow is off, that opens in that gap leaves the viewer on the paused window.
When that window closes, nothing in reed picks the next one, since it is no own window.
A booted session starts with follow on, so an ordinary agent is not affected.
I did not drive this case in tmux.

### [LOW] The paused window is not always the one in view

**Location:** `internal/reedengine/pausedwindow.go:101`

**Issue:** Restoring one paused run first revives every earlier worktree's recorded session.
Those sessions are then already up when their own restore runs, so `takeViewer` is false and only the untouched-shell check can select the paused window.
That check is always false on Windows, and false on Linux for a shell that queries its terminal at startup.
The run's terminal then opens on the empty shell.
The same happens when a boot succeeds and the window creation fails, and the next tick retries.

### [LOW] The dobby logs a restore that did not happen

**Location:** `internal/dobbyengine/pausedruns.go:44`

**Issue:** `RestorePausedWorktree` answers false for a session with a live strand, and `restorePausedRun` drops that answer.
A dobby restarted while tmux stayed up therefore logs `restore paused <slug>` for every covered run.

### [LOW] The operator's own Claude sessions lack the switch

**Location:** `internal/shuttleengine/claudeengine/accountregistry.go:293`

**Issue:** `OperatorLaunch` returns an environment with `CLAUDE_CONFIG_DIR` alone, and `startOperatorSession` in `internal/claudecli/machine.go` runs it.
The goal says "every Claude session it launches or resumes", and the change description says "every Claude session lym starts".
The goal's reason, a session that already gets a skill list from lym, does not hold for these sessions, so its words and its reason point different ways.

### [LOW] The change description does not name the tests left unrun

**Location:** `_lym/landing/summary.md:52`

**Issue:** `TestWindowsAndLayout_RealTmux` and `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` changed, and the latest verify call ran neither.
The description's account of what to check by hand names neither.

### [LOW] Two messages still promise that the viewer never moves

**Location:** `internal/shuttlecli/run.go:135`

**Issue:** The `--anchor hidden` refusal and the one in `internal/shuttleengine/spec.go:297` say a keep-viewer strand leaves the viewer where it is.
The comments of `newAgentWindowSelected` and `newAgentWindowTakesViewerLocked` say they decide whether a new window takes the viewer, but `spawn.go:343` now adds a second condition.

### [NIT] Two comments in the pause hold describe one line only

**Location:** `internal/pauserecord/hold.go:40`

**Issue:** `Notify` "receives the one line a wait writes when it starts", and `heldLine` renders the line written "when it starts".
Under `NotifyChanges` both also serve later lines.

### [NIT] The overview misses the new verb and the new trigger

**Location:** `docs/overview.md:1135`

**Issue:** Line 450 lists `held` among the tender verbs and line 1135 does not.
Line 2303 says a resumed run runs the Open-Window command again, and leaves out the restore at a hub start.

## Rejected

- code-correctness F5, the terminal read may target an empty pane id: `upLocked` always records the shell pane, and a missing state file gives an empty shell window, which returns early. No writer was shown that leaves a live session with a marked shell window and no recorded pane.
- code-scope S1 and S2 and code-correctness F3 are merged into F1, since one change to what is owed settles all three.
- code-scope S3 is the same defect as code-correctness F1, kept as F2 at LOW because it needs `--focus=false` or follow turned off, and a gap of at most five seconds.
- code-correctness F4 is merged into F3, which names the more common way to reach it.
- code-scope's statement that the three builders are the only production launches under `internal/` and `cmd/` is wrong: `internal/claudecli/machine.go` starts one too, which F5 raises.
