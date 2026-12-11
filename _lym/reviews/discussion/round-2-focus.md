---
round: 2
exclude_lenses: []
focus:
  - "decision-record.md D4, who settles a hub reflection: the shuttle runner, the run directory and the attempt directory belong to one dobby's worktree (`runnerAgentShuttle` in internal/beamcli/dobbyagents.go, `Runner.StopStrand` and `removeStrandIfPresent` in internal/shuttleengine). Can a dobby in another worktree, or the loss of the starter's worktree (`exitWorktreeGone` in internal/dobbyengine/loop.go), leave two agents over the same notes, or a record that nothing ever settles?"
  - "decision-record.md D4, start and retry: walk a crash or a failure at each step between copying the notes, writing the record, starting the agent and recording its strand. Walk too an agent that ends with no report after a failed `lym selfreport create`. What bounds how often a second agent starts and how often issues are filed again?"
  - "decision-record.md D2 and Constraints, the hand-off in `Land` (internal/battenshed/land.go): who writes the copies, given that `PATTERN-run-records` names `internal/friction` as the one writer of a run's friction note; where in `Call` it runs relative to the land lock, the no-code early return and the prime pull; how long it can wait on the hub friction lock and what that holds up; and which notes are copied after a crash mid-copy or a `lym batten goto` back to `Run-Shed`."
  - "decision-record.md D3, D4 and D5, the `runs/<slug>/` layout: `scanNotes` (internal/frictionengine/reflect.go) skips directory entries. Do the trigger count, the covered-notes list, the attempt directory, the prompt's note list and the cleanup of run subdirectories agree on one layout that the stated code can read?"
  - "decision-record.md D6, closing and reopening the task window: does the window-closed predicate hold after `lym batten goto` to an earlier row, given that `shedengine.Goto` only appends to history; which paths read it; what evidence pins the exit status of an attach ended by `detach-client` under tmux and under psmux on native Windows; and does the bound state every client the detach reaches on the hub-wide reed server?"
---

All four lenses raised findings at MEDIUM or worse, so none is excluded.
