# Full autonomy: a periodic dobby check finds stuck runs

## Goal

Under `beam.autonomy: full` no run stalls silently.

The entry is labelled `bug` for GitHub issue #319.
Observed fault: on 2026-11-30 two Code-Bouncer escalations, `hub-wide-max-runs` attempt-2 (spawned 09:59:41 +01:00) and `landing-batch-gather-window` attempt-1 (spawned 10:19:31 +01:00), each left an arbiter attempt directory holding only `attempt.json` with an empty `strand_guid`, no `prompt.md`, no envelope and no verdict.
The runs sat halted until the operator noticed.
Reproduction: change the arbiter stencil in a build, deploy it while a run's driver still runs the older build, and let that run reach a review escalation the arbiter takes;
the attempt directory is left holding only `attempt.json` and the run is handed back.

## Scope

In:

- The fix of the arbiter spawn failure (D2, D3).
- New stall kinds in the dobby's existing stall chase: an arbiter left without a driver, a halt with no settling action, idle agents with no recorded wait, a gate or verify past its budget, and a row that overran its usual time (D4 to D9).
- A run halted at one of its own batten rows, which the chase and the severe post then read as they read a task pair's halt (D5).

Out:

- Any change to the stop settling the `self-healing-autonomy` project landed: the settlement table and the halt facts stay as they are.
  The three existing chase kinds and the severe-halt Slack post stay as they are but for two widenings.
  D5 has them read the halt of a run whose batten status is `blocked`, `failed` or `awaiting` as well as a running run's task pair;
  and under D9's precedence a chase of a new severe kind can cover a later stall of an existing kind at the same key while it stands, as an existing kind's chase can cover a later new stall.
- Automatic intake and triage under full autonomy, which the note `intake-under-full-autonomy` holds (operator, 2026-11-30).

## Decisions

### D1 — One home: the dobby's stall chase

The new stall kinds join the stall chase in `internal/dobbyengine/severe.go`, on the dobby's probe tick, under the levels `true` and `full` as the existing chase runs.
Each new kind keeps a stall record in the dobby state record as the existing kinds do, so a restarted dobby never repeats a chase or a severe post.

Rationale: the operator ruled the mechanism a periodic dobby check in lym code (2026-11-30), and `eba83180a` already holds the chase, its dedup state, its pause handling and its severe ladder;
a second loop would duplicate all four.
Stall detection serves both autonomy levels because the orch settles every halt under either.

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

### D9 — The chase line, its action and its ladder

Each chase line goes to the run's nearest live orch, the one the existing chase mails, which is the run's parent orch, and names the run, what is stuck, the time it has been stuck since, and the orch's action:

- an arbiter stall (D4) or an unsettled halt (D5): settle the stop as its hand-back notice says, by `lym loom resume`, a `goto` or a circling verb;
  for an escalation the drive handed back, rule on it as its relay notice or its escalation record says, with a circling verb, `lym loom resume` or a `goto`;
  for a halt at a batten row, settle it from the prime with `lym batten run` or `lym batten goto`, as its hand-back notice says;
- idle agents (D6): ask the idle agent for its state through creel, and hold the run with `lym tender pause --hold` when it does not move;
- a gate or verify stall (D7): the action the gate-hold notice names;
- a row overrun (D8): read the run's agents, nudge the one at work through creel, and hold the run when it does not move.

Precedence sorts the kinds into the severe kinds, which can be posted as severe (the three existing kinds, D4, D5 and D7), and the slow kinds (D6 and D8).
A chase of a severe kind at a stop key, or at a row for a running run, covers every later stall at that key while the chased stall stands: the later stall is recorded as covered and is not chased.
A chase of a slow kind covers only a later stall of a slow kind; a later stall of a severe kind at that key is chased and laddered as if no chase had gone.
Every cover, severe or slow, lasts only while its covering stall stands.
Once the covering stall has ended, each stall it covered that still stands, and each stall that opens later at that key, is chased from that moment on its own kind's interval;
under `full` a stall of a severe kind is posted as severe one `beam.halt_chase_min` interval after that chase, and a stall of a slow kind is never posted.
So a halt D4 chased gets no `settle: orch` chase while the D4 stall stands, a fresh halt at the same key after it ends is chased anew,
and an unanswered question after a D6 chase is still chased and, under `full`, posted as severe.
A covering stall that a pause holds after its chase covers nothing once the pause lifts, though it stays held as the existing chase keeps a chased stall held.
Each stall it covered that still stands and was never chased is chased on its own kind's interval counted from the lift, as `liftStall` treats an unchased stall;
under `full` a stall of a severe kind is then posted one `beam.halt_chase_min` interval after that chase.
The dobby state record keeps each chased stall with its key and kind in the run's severe memory, as it keeps the existing stalls.
A chased stall leaves that memory when it ends, so its key covers nothing after it.
A pause holds the chased stalls as it holds the run's other stalls, and a level that reads off drops them with the rest of the run's severe memory.

The chase and severe intervals of the new kinds run on awake time, `pauserecord.AwakeSince` over the state record's sleeps, as `gatehold.go` measures its bound;
the three existing kinds keep their wall-clock intervals.
Under `full`, a D4, D5 or D7 stall still standing one `beam.halt_chase_min` interval after its chase is posted as severe, held by a pause as the existing chase is.
A D6 or D8 stall is chased and never posted as severe, since slowness alone is no severe halt.
`contracts/orchrole/role-autonomy.md`'s Chases section names each new kind with its action.

Rationale: the entry asks that each mail names the run, what is stuck, since when and the action;
one chase per key keeps one severe post per stall, as the role's rules promise, and a slow kind's chase never silences a stall that can go severe.
A cover ends with its stall, and a held stall covers nothing after its pause lifts, so no stall stays silent behind a stall nobody is still chased about.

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

None.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 3: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-3-review.md; fixer report: _lym/reviews/discussion/round-3-fixer-report.md.
  - d13-provenance-rebuilt-from-issue-numbers (class design, severity BLOCKING, open in rounds 3)
<!-- /lym:carry-over Discussion-Review -->

## Acceptance criteria

- D2: a tier0 test in `internal/shedarbiter` drives a call whose prompt render fails and checks that no attempt record exists afterwards and the next call still has the full spawn budget;
  it fails on the merge base, where the call leaves `attempt.json` with an empty `strand_guid`.
  A tier0 test in `internal/sheddriver` drives a tackler call whose render fails and checks that no attempt record exists afterwards and that the next call at the same stop key spawns a fresh tackler with the full budget;
  it fails on the merge base, where the record is written first.
- D3: a tier0 test in `internal/sheddriver` has the arbiter seam return an error wrapping `stencilstore.NewerBoardCopyError` at an awaiting review escalation and checks that the driver hands over to the on-disk build with the stop's class `stale-build` and no halt counted at the row;
  a second case does the same through the tackler, and a third, with the hand-over already recorded in the settle records under the same build at that awaiting stop, checks that the driver hands back.
  It fails on the merge base, where the driver hands back.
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
- D6: a tier0 test checks that the idle condition opens a stall after the quiet window and is chased `beam.halt_chase_min` of awake time after that and not before,
  that a recorded machine sleep inside either span does not count, that the plan-ahead record's `parked` mark, `Beam-Await` and the raddle split approval hold it off, and that a zero quiet window sends no stall.
- D7: a tier0 test checks that a gate hold past the gate-hold bound and a running verify marker past `beam.gate_hold_min` of awake time since its `Started` are chased, and a hold within its bound is not;
  that a `beam.gate_hold_factor` of 0 sends no gate stall and still sends the verify stall;
  and that a run whose autonomy is `true` gets the chase and no gate-hold notice, while one at `false` gets the notice, and one whose chase is held by a pause gets the notice;
  and that a hold past its bound under `true` sends exactly one line, the chase.
- D8: a tier0 test checks the bound for a phase with 5 or more landed runs in the 30-day window, the 60-minute floor, the 180-minute fallback for a thin phase and for a recipe with no phases, that a declared wait, `Beam-Await` and the raddle split approval are not chased, that medians kept in the state record are reused after a restart until they are 6 hours old, and that a failed computation keeps the previous medians.
- D1, D9: a tier0 test checks that a run with an arbiter stall chased at a stop key gets no later `settle: orch` chase at that key, that a chased stall is not chased again after a dobby restart, that under `full` a D4 stall is posted as severe one interval after its chase while D6 and D8 stalls never are, and that a pause holds a chase.
  Its rows also cover: a D6 chase at a row followed by a question stall, and a D6 chase followed by a D7 stall, each still chased and, under `full`, posted as severe;
  a D4 stall that ends, followed by a stall of a slow kind at the same key, which is chased and never posted as severe;
  a question chased and answered at a row, then an idle stall at that row, which is chased;
  a D4 stall that ends, followed by a D5 stall at the same stop key, which is chased;
  a D7 chase at a row, a question stall opened under it, and the D7 stall ending, after which the question is chased and, under `full`, posted as severe;
  a D7 chase at a row, a question covered under it, a pause and its lift with the gate hold still standing, after which the question is chased and, under `full`, posted as severe;
  and a new kind's chase measured on awake time across a recorded sleep.
  Review: each chase line names the run, what is stuck, since when and the orch's action D9 gives its kind, and `contracts/orchrole/role-autonomy.md`'s Chases section names each new kind with that action.

## Notes for the plan writer

- The stall chase's entry and per-run work sit in `internal/dobbyengine/severe.go`; its deps are wired in `internal/beamcli/dobbydeps.go`.
- D4's and D5's live-arbiter check needs a shuttle lookup of a run's strands by role, which shuttle has no form of today; read how `internal/shuttleengine` records a strand's run and role before adding it.
