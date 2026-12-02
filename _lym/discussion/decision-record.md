## Goal

The dobby chases idle agents with no recorded wait, a gate or verify past its budget and a row that overran its usual time

Takes: chase-arbiter-unsettled-halt's new kinds, run view and stall records; darn-gate-time-cut's verify marker (internal/verifytree/marker.go, Started) and gate slots; dependency-await-realign's plan-ahead parked mark (internal/loomshed/dependencyawait.go).
Delivers: D5's declared-wait readers, as D6 and D8 honour them: a wait-reminder row while running there, Beam-Await while running, the raddle split approval in interactive mode (proposed_session equal to session, no approval record), the plan-ahead record's parked mark while running, and runfsm's Parked state. D6 whole: the idle notice's condition opening a stall after the quiet window, chased beam.halt_chase_min of awake time later, a zero quiet window sending none, the notice unchanged. D7 whole: the gate-hold stall past the gate-hold factor times the largest tier timeout and the running verify marker's stall past beam.gate_hold_min of awake time, chased on the tick they open, the tick running the chase before the gate-hold notice, and the chase replacing the notice for autonomy true or full unless held by a pause or its send fails. D8 whole: the row-overrun bound from reportengine.ComputeTiming's TimingReport.Phases over a 30-day window through a seam wired in internal/beamcli, since internal/dobbyengine's seam allowlist keeps reportengine out, with the medians and their time in the state record, the named constants, the 60-minute floor and the 180-minute fallback. Of D1 it builds the three kinds' stall records under true and full; of D9 it builds their chase lines with the action bullets' text, their awake-time intervals and D7's severe post under full one beam.halt_chase_min interval after its chase, D6 and D8 never posted. The tier0 tests the D6, D7 and D8 criteria name.
Exports: The dobby's timing-medians seam and the declared-wait reading every chase kind can call.

## Scope

The part changes these packages:

- internal/dobbyengine (about 780 changed lines)
- internal/beamcli (about 170 changed lines)
- internal/battencli (about 50 changed lines)

## Decisions

### D6 — Stall: idle agents with no recorded wait

The condition of the dobby's idle notice, every agent of a running run idle with its driver alive and no wait live, opens a stall once it has held for the notice's quiet window.
The stall is chased `beam.halt_chase_min` after it opens, so the two bounds add up.
Idle time is measured as the notice measures it, less machine sleep and pauses, and a zero quiet window, the notice's off switch, sends no stall.
A declared wait as D5 defines it holds the stall off.
The idle notice itself stays as it is.

Rationale: the darn writer at `ahead-await-merge` sat idle 30 minutes and reached the orch only as an idle notice, which asks for no action.

### D7 — Stall: a gate or verify past its budget

The dobby's gate-hold notice in `internal/dobbyengine/gatehold.go` becomes a stall under its own condition and bound: a gate hold of a driven run past the gate-hold factor times the largest tier timeout, measured on awake time.
A verify marker of the run's tree that reads running is a stall once `beam.gate_hold_min` minutes of awake time have passed since the marker's `Started`, the bound the notice gives a holder with no tier, since a verify marker carries none.
A `beam.gate_hold_factor` of 0 turns the gate stall off as it turns the notice off; the verify stall stays on.
A gate or verify stall opens at its bound and is chased on the probe tick it opens, with no `beam.halt_chase_min` wait, as D4's is.
The dobby's tick runs the stall chase before the gate-hold notice, so the chase line is sent before the notice reads it.
For a run whose autonomy is `true` or `full` the chase replaces the gate-hold notice: a hold whose chase line is sent gets no notice, so one hold sends one line,
and while the chase is held by a pause or its send fails, the notice goes as today.
A run whose autonomy is `false` gets the notice as today.

Rationale: the dobby already detects a gate held too long, and a chase beside the notice over the same holds would send two lines for one hold;
the stall adds the orch's action and the severe ladder, and covers verify, which the notice does not read.

### D8 — Stall: a row that overran its usual time

A running run has a row-overrun stall when its current row and its status history's length have not changed for longer than the row's bound, measured less machine sleep and pauses, and it is in no declared wait as D5 defines it.
The bound is three times the median per-run seconds, sleep removed, of the phase holding the run's current row, over the landed runs of the run's recipe, and never under 60 minutes.
A phase's per-run seconds sum every row of that phase in the run, such as every Webster card and Code-Bouncer round of the webster phase, so the bound is a deliberately coarse ceiling, well above one row's usual time.
The medians are `reportengine.ComputeTiming`'s, read from `TimingReport.Phases`, called with a window opening 30 days before the computation.
A recipe the timing report holds no phases for, which is every recipe outside its run selection (`runRecipes` in `internal/reportengine`), takes a bound of 180 minutes;
so does a phase with fewer than 5 landed runs in the window, and a row no phase holds.
The dobby keeps the medians and the time it computed them in its state record, recomputes them once they are 6 hours old, and keeps the previous medians when a computation fails, or the 180-minute bound when it has none.
Factor, floor, sample count, fallback, window and age are named constants in `internal/dobbyengine`.

Rationale: the timing report already groups each recipe's rows into phases and medians them over the landed archive, so the row's usual time needs no new record;
a phase is coarser than a row, so the bound is generous and flags only a clear overrun.
Keeping the medians in the state record spares the archive reads on every dobby re-exec.

## Constraints

- Root cause of issue #319 (bug): the arbiter call ran inside a long-lived run driver whose binary predated `bc7ba275d` (landed 09:55 +01:00), which changed `loom-template-arbiter` and `bouncer-fragment-decision`.
  Evidence, from the hub's log archive and trace logs: stencilstore drift messages for exactly those two stencils at 09:57;
  no `loom: arbiter spawn` line for either failed attempt, though there is one for attempts at 09:38 and 10:23;
  and a `sheddriver: drive: handing the run back` line within about a second of each attempt's `spawned_at`.
  In `internal/shedarbiter/call.go` the attempt record is written before `shedarbiter.Prompt` renders, and `stencilstore.NewerBoardCopyError` is the render's refusal of a board copy a newer build wrote, so the render failure fits every observation.
  Unknown: the refusal's text, since the drive reports were not kept and the logs do not carry it.
  D2 and D3 hold whatever the render error was: D2 for any render failure, D3 for the newer-copy refusal.
- The existing chase (`eba83180a`) chases `settle: orch` halts, dead drivers past the respawn cap and unanswered creel questions after `beam.halt_chase_min`, on wall-clock intervals.
  This task adds kinds and D9's precedence, under which a chase of a severe kind covers every later stall at its key and a chase of a slow kind covers only slow ones, each only while its stall stands and no lifted pause holds it;
  it also has them read a batten run's own halt (D5), and changes nothing else in those three.
- `PATTERN-daemon-wakeups`: every new check runs on the dobby's existing probe tick or its own interval inside the loop; no new loop or ticker.
- The timing report groups a recipe's rows into phases (`internal/reportengine/timingspans.go`) and medians each phase's per-run seconds over landed runs with machine sleep removed (`reportengine.ComputeTiming`, whose `TimingReport.Phases` holds one `reportengine.PhaseMedian` per phase); it has no per-row median.
- The drive's hand-back writes the driver park marker after every hand-back but a friction-failed done (`internal/sheddriver/drivehandback.go`, `handBackRun`), and the plan-ahead record's `parked` mark is written only by the `Ahead-Await` and `Dependency-Await` rows (`internal/loomshed/dependencyawait.go`).

## Auto-mode assumptions

- D1: new stall kinds run under `true` as well as `full`.
- D4: an arbiter stall needs the driver lock released and no live arbiter strand, waits out the driver start grace, and is then chased at once.
- D7: the gate-hold chase replaces the notice for a run whose autonomy is on.
- D8: the row bound comes from phase medians over a 30-day window, with constants rather than config keys.
- D9: idle and overrun stalls are chased but never posted as severe, and their chase covers no stall of a severe kind.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - battencli-tests-handwrite-foreign-records (class design, severity BLOCKING, open in rounds 1, 2)
  - dobbyengine-tests-fake-foreign-seams (class design, severity BLOCKING, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D6: a tier0 test checks that the idle condition opens a stall after the quiet window and is chased `beam.halt_chase_min` of awake time after that and not before,
  that a recorded machine sleep inside either span does not count, that the plan-ahead record's `parked` mark, `Beam-Await` and the raddle split approval hold it off, and that a zero quiet window sends no stall.
- D7: a tier0 test checks that a gate hold past the gate-hold bound and a running verify marker past `beam.gate_hold_min` of awake time since its `Started` are chased, and a hold within its bound is not;
  that a `beam.gate_hold_factor` of 0 sends no gate stall and still sends the verify stall;
  and that a run whose autonomy is `true` gets the chase and no gate-hold notice, while one at `false` gets the notice, and one whose chase is held by a pause gets the notice;
  and that a hold past its bound under `true` sends exactly one line, the chase.
- D8: a tier0 test checks the bound for a phase with 5 or more landed runs in the 30-day window, the 60-minute floor, the 180-minute fallback for a thin phase and for a recipe with no phases, that a declared wait, `Beam-Await` and the raddle split approval are not chased, that medians kept in the state record are reused after a restart until they are 6 hours old, and that a failed computation keeps the previous medians.
