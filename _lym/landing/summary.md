# dobby: chase idle agents, a gate or verify past budget, a row overrun

Under `beam.autonomy` true or full, the dobby now opens and chases three more kinds of stall of a running run.
Before, an idle agent with no recorded wait reached the orch only as the quiet notice, which asks for no action,
and a gate hold past its bound only as the gate-hold notice.
A verify past its budget and a row far over its usual time reached no one.

## What changes

- **Idle stall.**
  It opens when the quiet notice's condition holds for a run: every agent idle for the quiet window, the driver alive, no wait live.
  It is chased `beam.halt_chase_min` of awake time after it opens.
  A zero quiet window opens none, and the quiet notice itself is unchanged.
- **Gate and verify stalls.**
  A gate hold of the run past the gate-hold bound opens a gate stall.
  A verify marker of the run's tree that reads running opens a verify stall once `beam.gate_hold_min` of awake time has passed since its `Started`.
  Both are chased on the probe tick they open.
  A `beam.gate_hold_factor` of 0 turns the gate stall off and leaves the verify stall on.
  The stall chase runs before the gate-hold notice in the tick.
  For autonomy true or full, a hold whose chase line was sent gets no notice, so one hold sends one line.
  While a pause holds the chase or its send fails, the notice goes as before.
  A run at autonomy false gets the notice as before.
- **Row-overrun stall.**
  It opens when the child's current row and status history length have not changed for longer than the row's bound,
  less machine sleep and pauses.
  The bound is three times the median per-run seconds of the phase holding the row, over the landed runs of the run's recipe, and never under 60 minutes.
  A phase with fewer than 5 landed runs in the window, a recipe the timing report holds no phases for, and a row no phase holds take 180 minutes.
  The medians are `reportengine.ComputeTiming`'s `TimingReport.Phases` over the 30 days before the computation.
  Because a phase sums every row of that phase in a run, the bound is a coarse ceiling that flags only a clear overrun.
- **Declared waits.**
  An idle or row-overrun stall is held off while the run is parked, while its child runs at a wait-reminder row or `Beam-Await`,
  while the plan-ahead record's `parked` mark is set,
  or at `Raddle-Write` in interactive mode while a proposal of the current session waits with no approval recorded.
- **Severe post.**
  Under full autonomy a gate or verify stall is posted as severe `beam.halt_chase_min` after its chase.
  An idle or row-overrun stall is chased and never posted, and its chase covers no stall of a severe kind.

## Design decisions

- The timing medians come through a seam, `SevereDeps.TimingMedians`, wired in `internal/beamcli`,
  because the `internal/dobbyengine` seam allowlist keeps `reportengine` out.
  `reportcli.ComputeTiming` now holds the computation `lym report timing` ran inline, so the dobby and the command share it.
  `reportengine.RowPhase` is the former `childRowPhase`, exported for the row-to-phase lookup.
- The medians and the time they were computed are kept in the state record as `timing_medians`.
  They are recomputed once 6 hours old, and only while a row has stood the 60-minute floor, since the computation reads the whole run archive.
  A failed computation keeps the earlier medians and is retried no sooner than 30 minutes later.
- The state record's per-run memory gains a `row` sight, the row and history length first seen and when, which the overrun clock measures from.
  A pause keeps it, because the clock leaves paused intervals out.
- A failed read of a declared wait, of the quiet notice's inputs, of the gate holders or a hold's task worktree, or of the verify marker
  keeps the recorded stalls of the kinds it decides and chases none of them on that tick.
- Stall durations of the new kinds, and of arbiter and unsettled-halt stalls, count awake time;
  halt, driver and question stalls still count wall time (`stallElapsed`).
- Named constants for the overrun factor, floor, sample count, fallback, window and age live in `internal/dobbyengine/runstall.go`.
  They are not config keys.
- `battencli` gains `DeclaredWait` and `VerifyRunning`, and the child reading now carries the run's recipe.
  An unreadable recipe reads as none and takes the fallback bound.
- `beam.gate_hold_factor`, `beam.gate_hold_min` and `beam.halt_chase_min` keep their keys and defaults;
  their template comments and `internal/dobbyengine/doc.go` describe the new reach.

## To check by hand

- Confirm that the hand-written raddle approval file and verify marker in `internal/battencli/dobbynotice_test.go`,
  and the faked foreign seams in `internal/dobbyengine/runstall_test.go`, match the real record formats.
- `lym report timing` now runs through the extracted `reportcli.ComputeTiming`; confirm its output is unchanged.
- Run a dobby against a run that sits idle past the quiet window with no wait, and one holding a gate past its bound,
  and confirm each sends one chase line and the gate hold sends no notice beside it.
  The timing computation against a real hub archive was not run.

## Merge danger

**Door:** one-way
**Blast radius:** dobby

A mistake reaches the dobby's chases and posts in `internal/dobbyengine`, the `timing_medians` and `row` fields of its state record,
the readers in `internal/battencli` and `internal/beamcli`,
and `lym report timing`, whose body moved into `reportcli.ComputeTiming`.
