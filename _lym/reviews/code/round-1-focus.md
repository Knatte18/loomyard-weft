---
round: 1
focus:
  - "internal/dobbyengine/runwatch.go driverSettles: RunView.DriverLockHeld is also held by dobby's own pass in flight (passes.go). Settle whether any batten stop that needs the orch, such as a halt awaiting an orch or arbiter decision or a gate hold, is read while the driver lock is still held. If so, the watch would keep that stop silent, against the entry's 'a line once the stop needs the orch'."
  - "Case 2 asks for no run-watch line and no autonomy forward. Settle whether the run notice, gate-hold, parked or autonomy forward paths (runnotice.go, gatehold.go, parked.go, beamcli/dobbydeps.go handRunLine) send their own forward for the same transient Worktree-Create stop, outside watchRun's new check."
  - "driverSettles tests run.State != runStateRunning on batten's state alone. Settle whether a child stop whose batten state is not running is now silenced under a held lock, against the doc's claim that the child's stops are untouched. Also settle whether a stale DriverLockHeld from a kept view can suppress a handed-back stop for longer than the summary claims."
  - "Case 1, internal/battencli/dobbyreads.go and hubgeom.ParentOfRecorded: settle whether forgetting board answers at TickStarts stops the prime dobby listing and passing a beam member in every interleaving. Cover the tick in which the beam's dobby creates the pair: the origin record then decides, and it must name the beam worktree, never the prime."
  - "Exit 82 (dobbyengine.PassExitDriverLive) is a new exit code of the `lym batten run` CLI. Settle whether any other reader of that verb's exit code treats 82 differently from 1: a start pass's readExit or refused-start handling, a hand pass from the orch, or another binary. Check the change description's Merge danger call of two-way with blast radius 'dobby' against that CLI-visible change."
  - "Test economy: settle whether the new TestDriveVerb row and the TestRunCmd_HeldRunLockRefusesNamingTheLockPath exit-code row pin the same behaviour twice."
---

Case 3 of the diff, the run-watch suppression, carries the most behaviour risk,
because the lock it keys on is held both by a dobby pass and by a hand `lym batten run`.
