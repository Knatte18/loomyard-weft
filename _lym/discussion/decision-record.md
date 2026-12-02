## Goal

The stall chase's precedence: severe and slow kinds, covers that last while their stall stands, and the orch role's Chases section

Takes: Every new stall kind from chase-arbiter-unsettled-halt (D4, D5) and chase-idle-gate-overrun (D6, D7, D8), with their stall records, chase lines, awake-time intervals and severe posts.
Delivers: D1's remaining steps: every new kind running on the dobby's probe tick under true and full and, across a dobby restart, never repeating a chase or a severe post. D9's remaining steps: each chase line naming the run, what is stuck, since when and its kind's action; the severe kinds (the three existing kinds, D4, D5, D7) and the slow kinds (D6, D8); a chase of a severe kind at a stop key, or at a row for a running run, covering every later stall at that key while it stands, and a slow kind's chase covering only slow kinds; covered stalls chased on their own interval once the cover ends; a covering stall held by a pause covering nothing once the pause lifts, with each never-chased covered stall chased from the lift as liftStall treats an unchased stall; a chased stall leaving the severe memory when it ends; the three existing kinds kept on wall-clock intervals; contracts/orchrole/role-autonomy.md's Chases section naming each new kind with its action. The tier0 test the D1, D9 criterion names.
Exports: No new symbol: the severe memory's kind class and cover rules over every stall kind.

## Scope

The part changes these packages:

- internal/dobbyengine (about 470 changed lines)
- contracts/orchrole (about 30 changed lines)

## Decisions

### D1 — One home: the dobby's stall chase

The new stall kinds join the stall chase in `internal/dobbyengine/severe.go`, on the dobby's probe tick, under the levels `true` and `full` as the existing chase runs.
Each new kind keeps a stall record in the dobby state record as the existing kinds do, so a restarted dobby never repeats a chase or a severe post.

Rationale: the operator ruled the mechanism a periodic dobby check in lym code (2026-11-30), and `eba83180a` already holds the chase, its dedup state, its pause handling and its severe ladder;
a second loop would duplicate all four.
Stall detection serves both autonomy levels because the orch settles every halt under either.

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

## Acceptance criteria

- D1, D9: a tier0 test checks that a run with an arbiter stall chased at a stop key gets no later `settle: orch` chase at that key, that a chased stall is not chased again after a dobby restart, that under `full` a D4 stall is posted as severe one interval after its chase while D6 and D8 stalls never are, and that a pause holds a chase.
  Its rows also cover: a D6 chase at a row followed by a question stall, and a D6 chase followed by a D7 stall, each still chased and, under `full`, posted as severe;
  a D4 stall that ends, followed by a stall of a slow kind at the same key, which is chased and never posted as severe;
  a question chased and answered at a row, then an idle stall at that row, which is chased;
  a D4 stall that ends, followed by a D5 stall at the same stop key, which is chased;
  a D7 chase at a row, a question stall opened under it, and the D7 stall ending, after which the question is chased and, under `full`, posted as severe;
  a D7 chase at a row, a question covered under it, a pause and its lift with the gate hold still standing, after which the question is chased and, under `full`, posted as severe;
  and a new kind's chase measured on awake time across a recorded sleep.
  Review: each chase line names the run, what is stuck, since when and the orch's action D9 gives its kind, and `contracts/orchrole/role-autonomy.md`'s Chases section names each new kind with that action.
