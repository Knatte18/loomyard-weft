# Resume the runs a beam stop ended under the beam's next dobby

`lym beam stop` ends a worktree's dobby together with the processes below it, the run loops it drives included.
Each of those loops recorded the end as one lym made on purpose (`loop-ended-by-lym`).
When `lym beam start` brought up the next dobby, its first pass of each run found that deliberate stop,
and the Go driver's rule table handed the run back.
Every run then stood halted, from Worktree-Create through Land, with a hand-run `lym shed step <slug> --until-stop` as its way forward.
A run restarted by hand that way runs in the caller's process scope,
which is the scope a beam stop and start is often used to leave.

Now a beam stop's end of the dobby works like a pause for the runs below it: the next dobby drives them on.
A cancel, a teardown or a hand-over to another machine still leaves a run halted for whoever settles it.

## What changes

- `runproc.SuspendRole` ends a role's processes as `EndRole` does.
  The end notice it writes for each process it signals carries a new `resumes` field.
  `orchcli.BeamDown` ends the dobby through it, so `lym beam stop` marks its end of the run loops as one to resume.
- `shedverbs.LoopSpec.EndedBy` now reports a `LoopEnder`: the ending process and whether the end resumes.
  A loop signalled by such an end marks its loop log with its own sender clause,
  "from lym's end of the run's processes for its next driver to resume, by …".
- The dead-loop stop reads that mark and reports the new cause `ResumeStopCause` (`loop-ended-by-lym-for-resume`).
  The envelope's loop object carries `resume_stop` instead of `deliberate_stop`.
  The run is still written failed, and the way forward says the next driver re-steps it.
- The Go driver's rule table gets a row just ahead of the deliberate-stop row.
  It re-steps a `resume_stop` stop within the interrupted re-step cap, whatever the row's interrupt policy, and hands it back past the cap.
  Batten's own runs and loom's child runs both go through this driver, so the batten run and its task run each re-step.
- The loom halt note still classifies the stop as deliberate, so it raises no anomaly reflection.

## Design decisions

- The resumable end is chosen by the caller of the end sequence, never read from its command line.
  Only `BeamDown`'s dobby end uses `SuspendRole`.
  Every other end keeps its notices without `resumes`: cancel, teardown, hand-over, reap and anchor change, as well as the pawl dobby end.
- `lym beam stop --all` downs task pairs before their dobbies, under a hub pause whose lift already resumes the runs it handed back.
  Its pair downs therefore stay as they were.
- A `resume_stop` stop is no `deliberate_stop`.
  A driver built before this change reads the stop as interrupted under its row's policy.
  It no longer hands every such stop back unconditionally.
- A run whose dead loop was already reported, with its status written failed, before the next dobby started gets no pass from the dobby and stays halted.
  The fix covers the case where the next dobby's pass finds the dead loop first, which is the case seen.

## Checks not run here

- A live `lym beam stop` and `lym beam start` on a hub with runs in flight was not run.
  The runs should go on under the new dobby, with no failing pass and no `loop-ended-by-lym` halt.

## Merge danger

**Door:** two-way
**Blast radius:** runs
