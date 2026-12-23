---
round: 1
focus:
  - "internal/reedengine/pausedwindow.go (OpenPausedWindow) with internal/reedcli/up.go (RestorePausedWorktree): can any step of the restore (withRevivalFirst, upLocked, ensureWatchdogSpawned, a later reconcile or watchdog pass) launch or revive an agent while the pause still covers the worktree?"
  - "internal/reedengine/pausedwindow.go (pausedWindowNeededLocked): after a tmux or machine restart, persisted strand pane ids may name panes the new server handed out again. Can a stale id read as a live strand, or can the shell or paused pane later be taken for a strand's pane?"
  - "Resume after a restore: the session and the paused window now exist when `lym tender resume` lifts the pause. Do the resume and revival paths still replay every strand, and where does the viewer land when the paused window closes itself?"
  - "internal/tendercli/held.go: does `lym tender held` reach its own wait in the root command path (network gate, pause gate, caller checks), and does the window behave as documented for a hub-wide pause, a changed entry and an unreadable record?"
  - "internal/dobbyengine/pausedruns.go and loop.go: does awaitsLift select exactly the runs the answer key means (paused or held runs after a hub start)? Check the single pausedRestoreOwed shot against runs not yet visible on the first tick, the retry set, and what the log line says when nothing was restored."
  - "internal/beamcli/dobbysessions.go and internal/battencli/window.go (ReopenRunWindow): the calls run inside the dobby tick. Can they block the loop, or act on the dobby's environment or gate rather than the run's? Is the terminal window opened for a paused run under rules that hold for it?"
  - "internal/reedengine/selvagepane.go (viewerOnUntouchedShellLocked) and terminalinput_linux.go: does the atime/ctime comparison answer 'typed in the shell' for a real shell pane, and do the tests exercise both answers on the changed path?"
  - "SCRIBE_NO_SESSION_REMINDER: enumerate every line by which lym launches, resumes or opens a Claude session, including any outside internal/shuttleengine/claudeengine, on both shell dialects, and check each carries it."
  - "Claims in docs, package comments and help text against the code, in particular internal/dobbyengine/doc.go, internal/reedengine/doc.go, internal/tendercli/held.go Long and docs/overview.md; and whether tests folded in internal/dobbyengine/parked_test.go still check what they did."
---

Seed focus for round 1, set from the diff's production code. No finding is pre-judged.
The decision record has a Goal section only; its Scope, Decisions and Acceptance criteria are empty, so the Goal is the answer key.
