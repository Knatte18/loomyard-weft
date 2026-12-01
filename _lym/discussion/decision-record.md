## Goal

The dobby chases an arbiter left without a driver and a halt with no settling action, batten-row halts included

Takes: arbiter-render-first's render-first attempt order and newer-copy hand-over, whose stamped hand-overs and fallback hand-backs D5 tells apart; dobby-parked-runs' and plan-ahead-start's internal/dobbyengine, internal/beamcli and internal/battencli.
Delivers: D4 whole and D5's stall, batten read and severe-post widening: a shuttle lookup of a run's live strands by run and role (filtering the live reed strand names parsed through agentname for loomengine.ArbiterRole), wired as a dobby seam in internal/beamcli/dobbydeps.go; an arbiter attempt reader (envelope, strand_guid, deadline) for the pair's and the batten run's own arbiter directory; the arbiter stall opening after driverStartGrace of awake time and chased at once; the unsettled-halt stall for an unstamped halt chased after beam.halt_chase_min; the chase and severe post reading runs whose batten status is blocked, failed or awaiting from the prime's stop record and driver lock, as childHalt in internal/battencli/dobbynotice.go reads the pair's. Of D1 it builds the two kinds' stall records in the dobby state record under true and full; of D9 it builds the two kinds' chase line with the first action bullet's text, their awake-time intervals and their severe post under full one beam.halt_chase_min interval after the chase. D5's declared-wait readers are chase-idle-gate-overrun's, since only D6 and D8 honour them. The tier0 tests the D4 and D5 criteria name.
Exports: The shuttle live-strand lookup by run and role, the arbiter attempt reader and the batten-run halt view the later chase parts read.

## Scope

The part changes these packages:

- internal/dobbyengine (about 600 changed lines)
- internal/beamcli (about 170 changed lines)
- internal/battencli (about 170 changed lines)
- internal/shuttleengine (about 110 changed lines)

## Decisions

### D4 — Stall: an arbiter attempt left without a driver

A run has an arbiter stall when the newest arbiter attempt at the run's current stop key has no envelope, no driver holds the run's driver lock, no live strand of the run's arbiter role (`loomengine.ArbiterRole`) reads through shuttle, a lookup by run and role that shuttle lacks today and this task adds, and either its `strand_guid` is empty or its deadline has passed.
The condition must hold for the driver-dead notice's start grace (`driverStartGrace`) of awake time before the stall opens,
so the stall waits out the gap between the arbiter's spawn and the strand's record, in which the live-strand lookup may not yet see the strand.
Once open, the stall is chased at once, with no `beam.halt_chase_min` wait, and its line says the arbiter is missing and the stop is the orch's to settle as a hand-back of the arbiter.
While a driver holds the lock, the attempt is the driver's: a start still inside its startup, which can take minutes behind a failed skill-load turn, is never chased, and the driver concludes the attempt itself at its deadline.
For a run halted at one of its own batten rows (D5), the attempt is read from the batten run's own arbiter directory, `shedrun.ArbiterDir` over the prime and the slug, at the batten run's stop key, and the lock is the prime's driver lock.

Rationale: after D2, an attempt is left with no strand when its spawn failed or its driver died during the spawn;
issue #319 asks that such a stop reaches the parent at once instead of waiting out its 30-minute deadline.
The live-strand check keeps an arbiter that was spawned but never recorded, and may still edit and commit, from being settled twice.

### D5 — Stall: a halt with no settling action

A run has an unsettled-halt stall when its run state is halted, its halt carries no `settle:` stamp at all, and for `beam.halt_chase_min` neither of these is live:
a driver holding the run's driver lock, or a live strand of the run's arbiter role read as D4 reads it.

An unstamped halt is D5's whatever the reason its stop's class is empty, or its stop has no record:
an awaiting escalation the arbiter does not admit, such as one whose cause goes to the run's parent or whose record is unreadable, which the drive hands back, relaying its parent notice when it has one;
the hand-back D3's hand-over falls back to when the on-disk build is unreadable or the hand-over cannot be recorded, since the drive retracks that stop with empty facts;
a restep or network-failure halt left with no stamp;
and a halt with no stop record, which a driver that died before tracking the stop leaves.

A declared wait, which D6 and D8 honour, is one of the following, each counted only in the run state it waits in:

- a row the dobby's wait reminders read as a wait, counted only while the run is running at that row, never for a halt there;
- `Beam-Await`, which holds the run running while it waits on the beam's members, counted only while the run is running there;
  a halt at `Beam-Await` is an error stop and no wait;
- the raddle split approval: a `Raddle-Write` row in interactive mode whose raddle state holds a passing proposal at its current session (`proposed_session` equal to `session`) and no approval record, counted while the run is running at that row;
  in perch mode the run's split perch reviews the proposal and nothing waits on the operator, so it is no declared wait;
- a recipe's planned park: the plan-ahead record's `parked` mark, which the `Ahead-Await` and `Dependency-Await` rows write naming their row, counted while the run is running, since a parked row yields and leaves the run as it was;
- `runfsm`'s Parked state, once `parked-run-state` adds it, counted in that state.

So no declared wait holds a halt off.

The driver park marker (`driver-parked`), which the drive writes after every hand-back but a friction-failed done, hand-overs included, is no declared wait.
So an unstamped halt with only that marker is D5's.
A halt the drive tracked under a non-empty class, a D3 hand-over whose successor failed to spawn included, is stamped by `recordHalt` and stays the existing chase's or lym's.
A halt stamped `settle: orch` stays the existing chase's, and one stamped `settle: operator` stays lym's severe post alone.

The stall chase and the severe post also read each run whose batten status is `blocked`, `failed` or `awaiting`, with no cancel under way and no pause covering it.
Such a run is halted at one of its own batten rows, such as Worktree-Create, Land or Worktree-Teardown, and its driver stamps the halt facts on its status and stop record in the prime.
Its halt facts come from the batten run's stop record in the prime, `shedrun.StopRecordFile` and `shedrun.StopRecordLock` over the prime and the slug, read as `childHalt` in `internal/battencli/dobbynotice.go` reads the pair's.
Its driver lock is the prime's, `RunView.DriverLockHeld`, and D4 reads the batten run's own arbiter directory, `shedrun.ArbiterDir` over the prime and the slug.
A batten halt with no stamp is D5's and one stamped `settle: orch` is the existing chase's: each is chased after `beam.halt_chase_min` and laddered as a severe kind.
One stamped `settle: operator` gets lym's severe post.

Rationale: the existing chase sees only halts stamped `settle: orch`; a halt handed back with no class, an escalation relayed to the parent, or one whose driver died before stamping it, otherwise waits silently.
The chase read only runs whose batten status is `running`, and only the task pair's stop record, so a batten run's own halt got the driver's one notice and nothing after it.
The orch settles every such halt, so none is exempt;
the declared waits keep member waits, planned parks and the operator's split approval out of D6 and D8, which read running runs.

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
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - no-root-cause-trailer-or-no-bug-fixed (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D4: a tier0 test in `internal/dobbyengine` checks that an attempt at the current stop key with an empty `strand_guid` and no driver lock is chased once the start grace of awake time has passed and not before,
  that the same attempt with the lock held is not, that the same attempt beside a live strand of the arbiter role is not, that an attempt past its deadline with no live strand and no lock is chased, and that an attempt at an earlier stop key is not;
  and that an attempt in the batten run's own arbiter directory of a run blocked at a batten row, with no prime driver lock and no live strand, is chased.
- D5: a tier0 test checks that a halt with no `settle:` stamp, no driver lock and no live arbiter is chased after `beam.halt_chase_min`, that each settling action holds it unchased, and that halts stamped `settle: orch` or `settle: operator` are not D5's.
  Its rows: a halt whose driver died before tracking its stop, left with only the driver park marker, is chased;
  a restep or network-failure halt left with no stamp is chased;
  a D3 hand-over whose successor failed to spawn is stamped and is not D5's;
  an awaiting escalation the arbiter refuses, relayed and handed back with no stamp, is chased;
  a hand-back after D3's hand-over failed on an unreadable on-disk build is chased;
  a halt at a row the wait reminders read as a wait is chased;
  a batten run blocked at Land with no stamp is chased, one stamped `settle: orch` is chased, and one stamped `settle: operator` is posted as severe;
  a batten run awaiting at a batten row with no stamp, no prime driver lock and no live arbiter is chased.
