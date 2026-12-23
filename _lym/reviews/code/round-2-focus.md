---
round: 2
focus:
  - "In internal/dobbyengine (pausedruns.go, loop.go, doc.go), does every paused or held run get its window restored? Check a run left out of one tick's listing (internal/battencli/dobbyreads.go), a run under both an operator's hold and an adopt hold that later clears, a restore still owed when the dobby re-execs, and whether a retry lasts until it succeeds or the pause lifts, as doc.go says. Check too that no restore starts an agent or disturbs a session with a live strand."
  - "In internal/dobbyengine/parked_test.go, do the restore subtests still assert what their names say, and would they fail if the restore were broken?"
  - "Around the paused window in internal/reedengine (pausedwindow.go, spawn.go, ownwindow.go), which window is a viewer left on: when a session was already booted by an earlier worktree's revival, when window creation fails and is retried, and when an agent opens with --focus=false or follow off before the paused window closes?"
  - "Does the dobby log `restore paused <slug>` only for a restore that happened (internal/dobbyengine/pausedruns.go, restorePausedRun in internal/beamcli/dobbysessions.go)?"
  - "OperatorLaunch in internal/shuttleengine/claudeengine/accountregistry.go, run by startOperatorSession in internal/claudecli/machine.go: do its environment, the task's goal and _lym/landing/summary.md agree on which Claude sessions carry SCRIBE_NO_SESSION_REMINDER?"
---
