## Goal

Arbiter and tackler calls render their prompt before recording the attempt, and a newer stencil board copy hands the run over

Takes: Main as it stands; no other part and no running task changes internal/shedarbiter or internal/sheddriver.
Delivers: D2 whole: shedarbiter.Call's settleFresh (internal/shedarbiter/call.go) and sheddriver.TacklerCall's settleFresh (internal/sheddriver/tackler.go) render the prompt before the attempt record, then attempt record, prompt file, spawn and strand as today, so a render failure writes no attempt and spends no spawn. D3 whole: the drive's arbiter and tackler judge errors (internal/sheddriver/drive.go) that wrap stencilstore.NewerBoardCopyError retrack the stop with stopclass.ClassStaleBuild and hand over through the existing handOver; the drive hands back as today when the HandOver seam is unwired (batten's driver), the on-disk build is unreadable or is the running build, or handedOver finds a hand-over at the same stop key under the on-disk build's label; every other judge error hands back. The tier0 tests the D2 and D3 criteria name.
Exports: No new symbol: the render-first call order and the driver's hand-over on a newer stencil board copy, whose hand-backs and stamped hand-overs chase-arbiter-unsettled-halt reads.

## Scope

The part changes these packages:

- internal/shedarbiter (about 50 changed lines)
- internal/sheddriver (about 250 changed lines)

## Decisions

### D2 — The arbiter and tackler calls render their prompt before they record the attempt

`shedarbiter.Call` renders the arbiter prompt before it writes the attempt record;
a render failure returns its error with no attempt record written, so it spends none of the run's `MaxSpawns` and leaves no attempt for a later call to attach to.
The order after the render is: attempt record, prompt file, spawn, strand recorded, as today.

The tackler call, `sheddriver.TacklerCall`, also renders its prompt before it writes its attempt record,
so a render failure leaves no attempt and spends none of the run's tackler spawns.
Its prompt inputs need only the attempt directory's paths, not the record.
The order after its render is the arbiter's.

Rationale: today `attempt.json` is written first, so the render failure behind issue #319 left an empty attempt that counted as a spawn and that a later call read as a missing arbiter.
The tackler writes its attempt first too, so after D3's hand-over of its newer-copy refusal the successor driver would read that attempt as open, find no live tackler and hand back with no verdict.

### D3 — A newer stencil board copy hands the run over to the on-disk build

When the arbiter's or the tackler's judge call returns an error wrapping `stencilstore.NewerBoardCopyError`, the driver hands the run over to a fresh driver of the on-disk build through its existing hand-over, instead of handing the run back.
Before it records the hand-over, the driver retracks the stop with the class `stopclass.ClassStaleBuild`, replacing a review or budget escalation class it tracked the stop under, so the hand-over counts as no halt at the row.
Bound: only that error type takes the hand-over.
The driver hands back as today when its hand-over seam is unwired, when the on-disk build is unreadable or is the running build, and when the settle records already hold a hand-over at the same stop key under the same build.
That last check reads the settle records itself through `handedOver`, against the on-disk build's label, before it hands over:
the drive computes `facts.HandedOver` only for a stop `binaryEligible` admits, and an awaiting review escalation is not one.
Every other judge error still hands back, and the chase covers the halt it leaves.
Batten's driver wires no hand-over seam (`driverDepsFor` in `internal/battencli/drive.go` sets no `HandOver`),
so at a batten row the driver hands back as today, and D5's chase of a batten run's halt covers that halt.

Rationale: the refusal's own way forward is "restart the run's driver on the current lym binary", which the driver can do itself, as it already does for a blocked stop after a deploy.
The rule table settles an awaiting review escalation through the arbiter before its hand-over rule is reached, so a stale driver at an escalation never handed over.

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

## Acceptance criteria

- D2: a tier0 test in `internal/shedarbiter` drives a call whose prompt render fails and checks that no attempt record exists afterwards and the next call still has the full spawn budget;
  it fails on the merge base, where the call leaves `attempt.json` with an empty `strand_guid`.
  A tier0 test in `internal/sheddriver` drives a tackler call whose render fails and checks that no attempt record exists afterwards and that the next call at the same stop key spawns a fresh tackler with the full budget;
  it fails on the merge base, where the record is written first.
- D3: a tier0 test in `internal/sheddriver` has the arbiter seam return an error wrapping `stencilstore.NewerBoardCopyError` at an awaiting review escalation and checks that the driver hands over to the on-disk build with the stop's class `stale-build` and no halt counted at the row;
  a second case does the same through the tackler, and a third, with the hand-over already recorded in the settle records under the same build at that awaiting stop, checks that the driver hands back.
  It fails on the merge base, where the driver hands back.
