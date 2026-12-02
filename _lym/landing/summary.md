# Dobby chases idle agents, overlong gates and verifies, and row overruns

Under `beam.autonomy` `true` or `full`, the dobby's stall chase now reads three stalls of a running run whose driver is at work.
Before, such a run reached the orch only through informational notices: an idle child got a quiet notice that asks for no action,
a gate hold past its bound got a gate-hold notice, a verify that hung got nothing, and a row that ran for hours got nothing.

## What changes

- **Idle stall.**
  The quiet notice's condition (every agent idle for the quiet window, driver alive, no wait live) opens a stall on the probe tick it holds.
  The stall is chased `beam.halt_chase_min` of awake time after it opens, so the two bounds add up.
  A zero quiet window opens none, and the quiet notice itself is unchanged.
  The chase line names the row, the idle start and the action: ask the idle agent through creel, and hold the run with `lym tender pause --hold` when it does not move.
- **Gate and verify stalls.**
  A gate hold of the run past the gate-hold notice's bound opens a gate stall,
  and a verify of the run's task worktree running past `beam.gate_hold_min` of awake time since its marker's `Started` opens a verify stall.
  Each is chased on the probe tick it opens; the gate chase line carries the notice's facts (slots, tier, bound, process tree).
  A `beam.gate_hold_factor` of 0 opens no gate stall and leaves the verify stall on.
  The stall chase runs before the gate-hold notice in the tick, and a hold whose gate stall's chase was sent gets no notice, so one hold sends one line.
  A run at `false`, a chase held by a pause and a chase whose send failed still get the notice.
  Under `full` either stall is posted as severe one `beam.halt_chase_min` interval after its chase.
- **Row-overrun stall.**
  A running child at one row and history length past the row's bound, measured less machine sleep and pauses, opens a stall chased `beam.halt_chase_min` later.
  The bound is three times the median per-run seconds of the phase holding the row, over the landed runs of the run's recipe in the last 30 days, never under 60 minutes.
  A phase with fewer than 5 such runs, a recipe with no phases and a row no phase holds take 180 minutes.
  The medians come from `reportengine.ComputeTiming`'s `TimingReport.Phases`, through a new `TimingMedians` seam wired in `internal/beamcli`.
  The dobby state record keeps them with their time under `timing_medians`, recomputes them once 6 hours old, and keeps the earlier ones when a computation fails.
  The run's recipe comes from its child-recipe record, read into `ChildReading.Recipe`.
- **Declared wait.**
  `declaredWait` in `internal/dobbyengine/runstall.go` holds the idle and row-overrun stalls off while the run is parked,
  or its child runs at a wait-reminder row, at `Beam-Await` (the new `Severe.AwaitRows`),
  or at a row whose records `battencli.DeclaredWait` reads as waiting: the plan-ahead record's park mark,
  or `Raddle-Write` in interactive mode with a passing proposal at the current session and no approval recorded.
- **Never posted.**
  Idle and row-overrun stalls are slowness alone: they are chased and never posted as severe.
  Every new kind counts its intervals on awake time.
- **Readers and shared code.**
  `battencli.VerifyRunning` reads the task worktree's verify marker.
  `reportcli.ComputeTiming` now holds the timing report's computation, which the `report timing` verb and the dobby's seam share,
  and `reportengine.RowPhase`, formerly `childRowPhase`, is exported for the seam.
- **Docs.**
  The `internal/dobbyengine` package doc, the beam config doc and `template.yaml` describe the new stalls.

## Design decisions

- No new loop or ticker: every read runs on the dobby's probe tick.
  The idle stall takes the quiet finding the run notices made earlier in the same tick, so the agents are read once.
- The medians are computed only once a row has stood the 60-minute floor, since no bound is shorter.
  A failed computation waits 30 minutes (`timingMediansRetry`) before the next try, because it reads the whole run archive and spawns journalctl.
- A row's clock starts at the child status's write time when the dobby first sees the row and history length, and the sight is kept in the run's severe memory, through pauses too.
- The gate stall uses the gate-hold notice's own bound, so a holder with no tier is bounded by `beam.gate_hold_min`, as its notice is.
- A gate stall counts as chased once its chase line was sent; under `full` a chase that found no orch strand counts as sent, as the existing chase does, and the notice is then skipped too.
- A run may stand in several of these stalls at once, such as a gate stall and a row overrun; the precedence among stall kinds is not part of this change.
- A failed read keeps the recorded stalls of the kinds it decides: a declared-wait read keeps idle and overrun stalls, a holder read keeps gate stalls, a verify-marker read keeps the verify stall.
- The change reaches `internal/reportengine` and `internal/reportcli` beyond the dobby's packages, for the exported row-phase lookup and the shared timing computation.

## To check by hand

- Nothing here ran against a live hub; the tier0 tests in `internal/dobbyengine` and `internal/battencli` cover the stalls and readers.
- Check how long the first timing-median computation takes on a real hub, since it runs inside a probe tick of the dobby.
- Check a gate hold past its bound under `beam.autonomy` `true` sends the chase and no gate-hold notice.

## Merge danger

**Door:** two-way
**Blast radius:** dobby

The dobby's state record gains `timing_medians` and a run's `severe.row`; an older binary ignores both keys.
The radius is the stall chase and the gate-hold notice in `internal/dobbyengine`, their wiring in `internal/beamcli` and `internal/battencli`, and the `report timing` verb's computation, now shared.
