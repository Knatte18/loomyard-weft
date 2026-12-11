---
round: 1
focus:
  - "internal/orchcli/start.go: trace every launch and bind that writes State.ExitRelaunch (startOrch's relaunch, renewOrchAccount and moveAccount, adoptStrand) and the reset in internal/orchengine/watcher.go that goes through ResetForFreshLaunch without setting it. For each, settle whether keeping or clearing the mark serves the goal, including a resume of an exit-relaunched conversation that is itself refused at its first turn end, and whether the State.ExitRelaunch field comment describes what each path does."
  - "internal/orchcli/watch.go restartExitRelaunched: its comment says a resume carries no note because the resumed conversation already holds it. Settle whether that holds for every session the mark can be set on, including after a handoff cycle has given the same strand a new session, and on the usage-limit and tenting resumes."
  - "internal/orchcli/watch.go relaunch closure: restarts of a marked session now read the beam slug and render the exit note before restarting, Resume as well as Fresh. Settle what a failure of either does to a restart that would not use the note, given that a failed restart ends the watcher."
  - "internal/orchcli/start_test.go and internal/orchengine/state_test.go: settle which of the new behaviors a test would catch if broken, in particular the closure's dispatch on State.ExitRelaunch, a resume through restartExitRelaunched, adoptStrand clearing the mark, and whether the new table case asserts the note in the fresh prompt and fits the test name it sits under."
---

Seed pass over commit 6aab384d8. The run has a decision record and no plan, and the record's sections below `## Goal` are empty, so the goal text is the answer key.
