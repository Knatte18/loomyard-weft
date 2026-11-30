# Full autonomy: a periodic dobby check finds stuck runs, takes in issues and triages bugs

## Goal

Under `beam.autonomy: full` no run stalls silently, the hub repository's open issues are taken in without the operator, and new bug notes reach the orch to be started as darn light tasks.

The entry is labelled `bug` for GitHub issue #319.
Observed fault: on 2026-11-30 two Code-Bouncer escalations, `hub-wide-max-runs` attempt-2 (spawned 09:59:41 +01:00) and `landing-batch-gather-window` attempt-1 (spawned 10:19:31 +01:00), each left an arbiter attempt directory holding only `attempt.json` with an empty `strand_guid`, no `prompt.md`, no envelope and no verdict.
The runs sat halted until the operator noticed.
Reproduction: change the arbiter stencil in a build, deploy it while a run's driver still runs the older build, and let that run reach a review escalation the arbiter takes;
the attempt directory is left holding only `attempt.json` and the run is handed back.

## Scope

In:

- The fix of the arbiter spawn failure (D2, D3).
- New stall kinds in the dobby's existing stall chase: an arbiter left without a driver, a halt with no settling action, idle agents with no recorded wait, a gate or verify past its budget, and a row that overran its usual time (D4 to D9).
- Intake run by the dobby under `full` through a new intake agent, which the orch's operator-asked intake also uses (D10 to D12, D15).
- Bug-note triage: the dobby mails the orch new bug notes under `full`, and the orch role under `full` starts them as darn light tasks (D13, D14).
- The glossary lines D16 gives.

Out:

- Any change to the stop settling the `self-healing-autonomy` project landed: the settlement table, the halt facts, the severe-halt Slack post and the three existing chase kinds stay as they are.
- Intake or triage under `beam.autonomy: true` or `false`: there the orch runs intake only when the operator asks, now through the intake agent.

## Decisions

### D1 — One home: the dobby's stall chase, with intake and triage beside it

The new stall kinds join the stall chase in `internal/dobbyengine/severe.go`, on the dobby's probe tick, under the levels `true` and `full` as the existing chase runs.
Each new kind keeps a stall record in the dobby state record as the existing kinds do, so a restarted dobby never repeats a chase or a severe post.
Intake (D11) and triage (D13) run only under `full`, only in the hub prime's dobby on the prime owner machine, read with the prime's resolved `beam.autonomy`.

Rationale: the operator ruled the mechanism a periodic dobby check in lym code (2026-11-30), and `eba83180a` already holds the chase, its dedup state, its pause handling and its severe ladder;
a second loop would duplicate all four.
The operator tied intake and triage to `full`; stall detection serves both autonomy levels because the orch settles every halt under either.

### D2 — The arbiter call renders its prompt before it records the attempt

`shedarbiter.Call` renders the arbiter prompt before it writes the attempt record;
a render failure returns its error with no attempt record written, so it spends none of the run's `MaxSpawns` and leaves no attempt for a later call to attach to.
The order after the render is: attempt record, prompt file, spawn, strand recorded, as today.

Rationale: today `attempt.json` is written first, so the render failure behind issue #319 left an empty attempt that counted as a spawn and that a later call read as a missing arbiter.

### D3 — A newer stencil board copy hands the run over to the on-disk build

When the arbiter's or the tackler's judge call returns an error wrapping `stencilstore.NewerBoardCopyError`, the driver hands the run over to a fresh driver of the on-disk build through its existing hand-over, instead of handing the run back.
Before it records the hand-over, the driver retracks the stop with the class `stopclass.ClassStaleBuild`, replacing a review or budget escalation class it tracked the stop under, so the hand-over counts as no halt at the row.
Bound: only that error type takes the hand-over.
The driver hands back as today when its hand-over seam is unwired, when the on-disk build is unreadable or is the running build, and when the settle records already hold a hand-over at the same stop key under the same build.
Every other judge error still hands back, and the chase covers the halt it leaves.

Rationale: the refusal's own way forward is "restart the run's driver on the current lym binary", which the driver can do itself, as it already does for a blocked stop after a deploy.
The rule table settles an awaiting review escalation through the arbiter before its hand-over rule is reached, so a stale driver at an escalation never handed over.

### D4 — Stall: an arbiter attempt left without a driver

A run has an arbiter stall when the newest arbiter attempt at the run's current stop key has no envelope, no driver holds the run's driver lock, and either its `strand_guid` is empty or its deadline has passed with no live strand.
It is chased at once, with no `beam.halt_chase_min` wait, and its line says the arbiter is missing and the stop is the orch's to settle as a hand-back of the arbiter.
Its stall key carries the attempt number, so a later attempt is a new stall.
While a driver holds the lock, the attempt is the driver's: a start still inside its startup, which can take minutes behind a failed skill-load turn, is never chased, and the driver concludes the attempt itself at its deadline.

Rationale: after D2, an attempt is left with no strand when its spawn failed or its driver died during the spawn;
issue #319 asks that such a stop reaches the parent at once instead of waiting out its 30-minute deadline.

### D5 — Stall: a halt with no settling action

A run has an unsettled-halt stall when its run state is halted, its halt carries no `settle:` stamp at all, and for `beam.halt_chase_min` none of these is live:
a driver holding the run's driver lock, an arbiter attempt at the run's current stop key whose strand is live, or a declared wait.
A declared wait is a row the dobby's wait reminders read as a wait, a park mark, or `runfsm`'s Parked state once `parked-run-state` adds it.
A halt stamped `settle: orch` stays the existing chase's, and one stamped `settle: operator` stays lym's severe post alone.

Rationale: the existing chase sees only halts stamped `settle: orch`; a halt handed back with no class, or one whose driver died before stamping it, otherwise waits silently.

### D6 — Stall: idle agents with no recorded wait

The condition of the dobby's idle notice, every agent of a running run idle with its driver alive and no wait live, becomes a stall once it has held for `beam.halt_chase_min`.
Idle time is measured as the notice measures it, less machine sleep and pauses, and the notice's quiet window and its off switch apply to the stall too.
A declared wait as D5 defines it holds the stall off.
The idle notice itself stays as it is.

Rationale: the darn writer at `ahead-await-merge` sat idle 30 minutes and reached the orch only as an idle notice, which asks for no action.

### D7 — Stall: a gate or verify past its budget

The dobby's gate-hold notice in `internal/dobbyengine/gatehold.go` becomes a stall under its own condition and bound: a gate hold of a driven run past the gate-hold factor times the largest tier timeout, measured on awake time.
A verify marker of the run's tree that reads running past the same bound is a stall too.
The notice itself stays as it is.

Rationale: the dobby already detects a gate held too long, and a second bound over the same holds would send two lines for one hold;
the stall adds the orch's action and the severe ladder, and covers verify, which the notice does not read.

### D8 — Stall: a row that overran its usual time

A running run has a row-overrun stall when its current row and its status history's length have not changed for longer than the row's bound, measured less machine sleep and pauses, and it is in no declared wait as D5 defines it.
The bound is three times the median seconds, sleep removed, of the phase holding the run's current row, over the landed runs of the run's recipe, as `reportengine.PhaseMedian` gives it, and never under 60 minutes.
A phase with fewer than 5 landed runs, or a row no phase holds, takes a bound of 180 minutes.
The dobby keeps the medians and the time it computed them in its state record, recomputes them once they are 6 hours old, and keeps the previous medians when a computation fails, or the 180-minute bound when it has none.
Factor, floor, sample count, fallback and age are named constants in `internal/dobbyengine`.

Rationale: the timing report already groups each recipe's rows into phases and medians them over the landed archive, so the row's usual time needs no new record;
a phase is coarser than a row, so the bound is generous and flags only a clear overrun.
Keeping the medians in the state record spares the archive reads on every dobby re-exec.

### D9 — The chase line, its action and its ladder

Each chase line goes to the run's nearest live orch, the one the existing chase mails, which is the run's parent orch, and names the run, what is stuck, the time it has been stuck since, and the orch's action:

- an arbiter stall (D4) or an unsettled halt (D5): settle the stop as its hand-back notice says, by `lym loom resume`, a `goto` or a circling verb;
- idle agents (D6): ask the idle agent for its state through creel, and hold the run with `lym tender pause --hold` when it does not move;
- a gate or verify stall (D7): the action the gate-hold notice names;
- a row overrun (D8): read the run's agents, nudge the one at work through creel, and hold the run when it does not move.

Precedence: a run gets one chase per stop key, or per row for a running run.
The first kind to fire is chased; a later kind at the same key is recorded as covered and never chased.
This covers the existing kinds too, so a halt D4 chased gets no later `settle: orch` chase.
Under `full`, a D4, D5 or D7 stall still standing one `beam.halt_chase_min` interval after its chase is posted as severe, held by a pause as the existing chase is.
A D6 or D8 stall is chased and never posted as severe, since slowness alone is no severe halt.
`contracts/orchrole/role-autonomy.md`'s Chases section names each new kind with its action.

Rationale: the entry asks that each mail names the run, what is stuck, since when and the action;
one chase per key keeps one severe post per stall, as the role's rules promise.

### D10 — An intake agent and the verb that starts it

A new package `internal/intakeagent` (new) starts one intake agent: an interactive strand spawned through shuttle and reed, in the prime's reed session, with a spawned-role name from `internal/agentname`, a prompt rendered from a new stencil, a 30-minute timeout and a report file the agent writes.
The package keeps an intake record under `.lym`, named through `internal/lymdirs`, holding the strand GUID, start time, report path and starter (the dobby or the verb).
A new verb, `lym board intake start`, starts the agent under a lock around its check and its spawn, and refuses while the intake record names a live strand, naming it.
The stencil carries the outcome rules the orch's intake fork follows today in `contracts/orchrole/role-intake.md`: a new note, a fold, a close as noise or a close as already fixed, with the same conditions, writes and one-line-per-issue report.
The orch's intake on the operator's ask runs that verb instead of its own fork, and `contracts/orchrole/role-intake.md` keeps only the orch's part: list, start, and handle the `failed` lines of the `[dobby intake]` line D12 sends.

Rationale: the operator ruled that the dobby, not the orch, runs intake under `full` and spawns its own agent;
one agent for both callers keeps the intake rules in one place.

### D11 — The dobby's intake check

Under `full`, the prime's dobby lists open issues as `lym board intake list` does, through `internal/hubissues`, once per `beam.intake_interval_min` (new key, default 30, floored at 5).
The key is hub-wide, read from the prime's resolved config.
A non-empty list starts the intake agent as the verb does; an empty list, an error or a live agent starts nothing, and an error is logged and retried at the next interval.
Bound: at most one listing per interval and one intake agent at a time, both only under `full` in the prime's dobby.

Rationale: the listing costs no model call, so the agent is spawned only when there is work.

### D12 — The dobby concludes the intake agent and reports it

At every autonomy level, the prime's dobby concludes the agent the intake record names once its report exists or its 30-minute timeout has passed:
it stops the strand through shuttle's stop verb, clears the record, and posts one `[dobby intake]` line to the prime's orch naming the notes filed, the entries folded into, the issues closed and each `failed` line.
An agent that left no report gets a line saying so and naming `lym board intake start`;
its issues stay open, and under `full` the next interval lists them again.

Rationale: the entry asks for one line naming the notes filed and the issues closed;
the record lets a re-exec'd dobby conclude an agent an earlier process started, and the orch's operator-asked intake gets its report the same way.

### D13 — The dobby mails new bug notes for triage

Under `full`, the prime's dobby finds bug notes, entries of kind note labelled `bug` that are not Sketches, created after its triage watermark, and mails the prime's orch one `[dobby triage]` line listing each with its handle, slug and labels.
A note carrying an issue whose author is not the login of githubclient's token is listed apart, as left for the operator.
The watermark and the set of notes mailed live in the dobby state record; each note is mailed once.
A dobby with no watermark, on a first run or after its state record is lost or the prime owner machine changed, sets it to the time it starts, so notes from before then stay the operator's.
`internal/hubissues` gains the issue author, which GitHub's REST issue object carries as `user.login` (docs.github.com, REST API, Issues), and the token's login, from the authenticated-user endpoint.

Rationale: the intake agent's new bug notes and every run's filed bug notes then reach the orch with no operator step;
the operator asked for new bug notes to be taken in, and an issue an outsider wrote never starts work on autonomy's own word.

### D14 — Under full the orch starts triaged bug notes as darn light tasks

`contracts/orchrole/role-autonomy.md`'s Full autonomy gains a triage rule for a `[dobby triage]` line:

- The orch takes each listed bug note whose fix fits one darn light run.
- It bundles notes of the same package into one task: it keeps one, folds the others into it with `lym board merge`, and promotes the kept note.
- It sets the task's recipe to `darn`, its profile to `light` and its `depends_on` to each running or released task that changes the same package, all before it releases the task, so its parent's dobby starts it only as darn light.
- A note whose fix needs more than darn light, a Sketch, a feature, a change of scope, or one the line lists as left for the operator stays a note.
- The orch posts one line to `<shortname>:SLACK` naming the tasks it started and the notes it left, with no `[operator]` prefix.

Bound: the rule lets the orch create tasks only from notes a `[dobby triage]` line lists for triage, only as darn tasks with the profile `light`, and only under `full`.
Under `true` the orch still files no task beyond a merge task.
The rule is held by the role text and review; the board's task guard admits the orch, as it does today.

Rationale: the operator ruled that incoming bugs are triaged and fixed automatically under `full`, and named large starts such as raddle splits as the risky step;
darn light on one bug bounds the work autonomy starts on its own.

### D15 — The intake agent creates, promotes and releases no task

The board's task guard refuses a task creation, a promotion and a release from a strand of the intake agent's spawned role, keyed on that role, with the refusal naming `"kind":"note"` as the way forward.
The run-agent check `IsRunAgentSession` and its other callers stay as they are.

Rationale: the intake strand's name carries no slug, so the guard as it stands would let it create, promote or release a task.

### D16 — The glossary names the intake agent and who makes a task

`internal/heddleengine/glossary.md` gains the line:
**intake agent**: the agent the dobby, or the orch on the operator's ask, starts to take the hub repository's open issues onto the board as notes or folds, or close them. Never: intake fork.

Its `task` line becomes:
**task**: an entry a run works; only the operator makes or promotes one, or the orch under full autonomy from a bug note the dobby's triage lists. Never: card, job.

Rationale: the intake agent is a new term, and D14 changes who may make a task.

## Constraints

- Root cause of issue #319 (bug): the arbiter call ran inside a long-lived run driver whose binary predated `bc7ba275d` (landed 09:55 +01:00), which changed `loom-template-arbiter` and `bouncer-fragment-decision`.
  Evidence, from the hub's log archive and trace logs: stencilstore drift messages for exactly those two stencils at 09:57;
  no `loom: arbiter spawn` line for either failed attempt, though there is one for attempts at 09:38 and 10:23;
  and a `sheddriver: drive: handing the run back` line within about a second of each attempt's `spawned_at`.
  In `internal/shedarbiter/call.go` the attempt record is written before `shedarbiter.Prompt` renders, and `stencilstore.NewerBoardCopyError` is the render's refusal of a board copy a newer build wrote, so the render failure fits every observation.
  Unknown: the refusal's text, since the drive reports were not kept and the logs do not carry it.
  D2 and D3 hold whatever the render error was: D2 for any render failure, D3 for the newer-copy refusal.
- The existing chase (`eba83180a`) chases `settle: orch` halts, dead drivers past the respawn cap and unanswered creel questions after `beam.halt_chase_min`;
  this task adds kinds and the precedence of D9, and changes nothing else in those three.
- `PATTERN-daemon-wakeups`: every new check runs on the dobby's existing probe tick or its own interval inside the loop; no new loop or ticker.
- `PATTERN-github-auth`: the dobby reaches GitHub only through `internal/hubissues`, which authenticates through `internal/githubclient`; the intake agent closes issues only through `lym board intake`.
- Darn's default profile is `light` (`lym board profiles`, 2026-11-30: `"defaults":{"darn":"light",…}`).
- The timing report groups a recipe's rows into phases (`internal/reportengine/timingspans.go`) and medians each phase over landed runs with machine sleep removed (`reportengine.PhaseMedian`); it has no per-row median.
- `hubissues` records no issue author today (`internal/hubissues/hubissues.go`).

## Auto-mode assumptions

- D1: new stall kinds run under `true` as well as `full`.
- D4: an arbiter stall needs the driver lock released, and is chased at once.
- D8: the row bound comes from phase medians, with constants rather than config keys.
- D9: idle and overrun stalls are chased but never posted as severe.
- D10: the orch's operator-asked intake moves onto the intake agent too.
- D11: the intake interval's default and floor.
- D13: triage takes only bug notes filed after its watermark, and leaves notes from outsiders' issues to the operator.

## Open risks

None.

## Acceptance criteria

- D2: a tier0 test in `internal/shedarbiter` drives a call whose prompt render fails and checks that no attempt record exists afterwards and the next call still has the full spawn budget;
  it fails on the merge base, where the call leaves `attempt.json` with an empty `strand_guid`.
- D3: a tier0 test in `internal/sheddriver` has the arbiter seam return an error wrapping `stencilstore.NewerBoardCopyError` at an awaiting review escalation and checks that the driver hands over to the on-disk build with the stop's class `stale-build` and no halt counted at the row;
  a second case does the same through the tackler, and a third, with the hand-over already recorded under the same build, checks that the driver hands back.
  It fails on the merge base, where the driver hands back.
- D4: a tier0 test in `internal/dobbyengine` checks that an attempt at the current stop key with an empty `strand_guid` and no driver lock is chased on that tick, that the same attempt with the lock held is not, that an attempt past its deadline with no live strand and no lock is chased, and that an attempt at an earlier stop key is not.
- D5: a tier0 test checks that a halt with no `settle:` stamp, no driver lock, no live arbiter and no declared wait is chased after `beam.halt_chase_min`, that each settling action and each declared wait holds it unchased, and that halts stamped `settle: orch` or `settle: operator` are not D5's.
- D6: a tier0 test checks that the idle condition held for `beam.halt_chase_min` is chased, that machine sleep inside the window does not count, that a park mark holds it off, and that a zero quiet window sends no stall.
- D7: a tier0 test checks that a gate hold past the gate-hold bound and a running verify marker past it are chased, and a hold within it is not.
- D8: a tier0 test checks the bound for a phase with 5 or more landed runs, the 60-minute floor, the 180-minute fallback for a thin phase, that a declared wait is not chased, that medians kept in the state record are reused after a restart until they are 6 hours old, and that a failed computation keeps the previous medians.
- D1, D9: a tier0 test checks that a run with an arbiter stall chased at a stop key gets no later `settle: orch` chase at that key, that a chased stall is not chased again after a dobby restart, that under `full` a D4 stall is posted as severe one interval after its chase while D6 and D8 stalls never are, and that a pause holds a chase.
  Review: each chase line names the run, what is stuck, since when and the orch's action D9 gives its kind, and `contracts/orchrole/role-autonomy.md`'s Chases section names each new kind with that action.
- D10: a tier2 test starts the intake agent through `lym board intake start` against a stand-in engine, checks the intake record names its strand, and checks that a second start while it is live is refused naming the live strand.
  Review: the intake stencil carries every outcome rule `contracts/orchrole/role-intake.md` gave the fork, and that file keeps only the orch's part.
- D11: a tier0 test checks that under `full` a non-empty listing starts one intake agent, that an empty listing, a listing error, a live agent, the level `true` and a dobby other than the prime's start none, and that the listing runs at most once per interval.
- D12: a tier0 test checks that the dobby concludes an agent the intake record names once its report exists, stops its strand and posts the `[dobby intake]` line with a note, a fold, a close and a `failed` line;
  that it does so for an agent the verb started under the level `true`;
  that a restarted dobby concludes an agent an earlier process started;
  and that an agent past its timeout with no report gets the no-report line.
- D13: a tier0 test checks that a bug note created after the watermark is mailed once, that a note older than it, a Sketch and a note of another type are not, that a note from an issue by another author is listed as left for the operator, that a restarted dobby does not mail a note again, and that a dobby with no watermark sets it to its start.
- D14: Review: `contracts/orchrole/role-autonomy.md`'s Full autonomy states the triage rule with its bundle, chain, recipe-and-profile-before-release and left-for-the-operator cases, and the `true` rules still let the orch file no task beyond a merge task.
- D15: a tier0 test in `internal/boardengine` checks that the task guard refuses a creation, a promotion and a release from the intake role's strand name and still admits the orch's.
- D16: Review: `internal/heddleengine/glossary.md` holds the intake agent line and the changed task line D16 gives.

## Notes for the plan writer

- The stall chase's entry and per-run work sit in `internal/dobbyengine/severe.go`; its deps are wired in `internal/beamcli/dobbydeps.go`.
- The judges' spawn seam in `internal/sheddriver/agentshuttle.go` is the precedent D10's spawn can follow.
- `lym board merge` folds entries in one atomic write, which D14's bundle uses.
