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

- Any change to the stop settling the `self-healing-autonomy` project landed: the settlement table, the halt facts and the severe-halt Slack post stay as they are.
  The three existing chase kinds stay as they are but for D9's precedence:
  a chase of a new severe kind can cover a later stall of an existing kind at the same key, as an existing kind's chase can cover a later new stall.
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
That last check reads the settle records itself through `handedOver`, against the on-disk build's label, before it hands over:
the drive computes `facts.HandedOver` only for a stop `binaryEligible` admits, and an awaiting review escalation is not one.
Every other judge error still hands back, and the chase covers the halt it leaves.

Rationale: the refusal's own way forward is "restart the run's driver on the current lym binary", which the driver can do itself, as it already does for a blocked stop after a deploy.
The rule table settles an awaiting review escalation through the arbiter before its hand-over rule is reached, so a stale driver at an escalation never handed over.

### D4 — Stall: an arbiter attempt left without a driver

A run has an arbiter stall when the newest arbiter attempt at the run's current stop key has no envelope, no driver holds the run's driver lock, no live strand of the run's arbiter role (`loomengine.ArbiterRole`) reads through shuttle, a lookup by run and role that shuttle lacks today and this task adds, and either its `strand_guid` is empty or its deadline has passed.
The condition must hold for the driver-dead notice's start grace (`driverStartGrace`) of awake time before the stall opens,
so the stall waits out the gap between the arbiter's spawn and the strand's record, in which the live-strand lookup may not yet see the strand.
Once open, the stall is chased at once, with no `beam.halt_chase_min` wait, and its line says the arbiter is missing and the stop is the orch's to settle as a hand-back of the arbiter.
While a driver holds the lock, the attempt is the driver's: a start still inside its startup, which can take minutes behind a failed skill-load turn, is never chased, and the driver concludes the attempt itself at its deadline.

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

Rationale: the existing chase sees only halts stamped `settle: orch`; a halt handed back with no class, an escalation relayed to the parent, or one whose driver died before stamping it, otherwise waits silently.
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
- idle agents (D6): ask the idle agent for its state through creel, and hold the run with `lym tender pause --hold` when it does not move;
- a gate or verify stall (D7): the action the gate-hold notice names;
- a row overrun (D8): read the run's agents, nudge the one at work through creel, and hold the run when it does not move.

Precedence sorts the kinds into the severe kinds, which can be posted as severe (the three existing kinds, D4, D5 and D7), and the slow kinds (D6 and D8).
A chase of a severe kind at a stop key, or at a row for a running run, covers every later stall at that key while the chased stall stands: the later stall is recorded as covered and is not chased.
A stall stays covered by a severe chase only while the covering stall stands.
Once the covering stall has ended, a covered stall of a severe kind that still stands is chased from that moment on its own kind's interval,
and under `full` it is posted as severe one `beam.halt_chase_min` interval after that chase; a covered stall of a slow kind stays covered.
Once the chased stall has ended, its key covers only a later stall of a slow kind, so a fresh halt at the same key is chased anew.
A chase of a slow kind covers only a later stall of a slow kind; a later stall of a severe kind at that key is chased and laddered as if no chase had gone.
So a halt D4 chased gets no `settle: orch` chase while the D4 stall stands, and an unanswered question after a D6 chase is still chased and, under `full`, posted as severe.
The dobby state record keeps each run's chased keys, each with the kind of its chase, in the run's severe memory.
A key stays there until the run's stop key or row moves on, including after the stall that covered it has ended.
The chased keys follow the stalls' own rules on a pause and on a level that reads off:
a pause keeps them as it keeps the run's stalls, and a level that reads off drops them with the rest of the run's severe memory.

The chase and severe intervals of the new kinds run on awake time, `pauserecord.AwakeSince` over the state record's sleeps, as `gatehold.go` measures its bound;
the three existing kinds keep their wall-clock intervals.
Under `full`, a D4, D5 or D7 stall still standing one `beam.halt_chase_min` interval after its chase is posted as severe, held by a pause as the existing chase is.
A D6 or D8 stall is chased and never posted as severe, since slowness alone is no severe halt.
`contracts/orchrole/role-autonomy.md`'s Chases section names each new kind with its action.

Rationale: the entry asks that each mail names the run, what is stuck, since when and the action;
one chase per key keeps one severe post per stall, as the role's rules promise, and a slow kind's chase never silences a stall that can go severe.
The chased keys outlive the stall memory, which the chase rebuilds from current readings on every tick.

### D10 — An intake agent and the verb that starts it

A new package `internal/intakeagent` (new) starts one intake agent: an interactive strand spawned through shuttle and reed, in the prime's reed session, with a spawned-role name from `internal/agentname`, a prompt rendered from a new stencil, a 30-minute timeout and a report file the agent writes.
The package keeps an intake record under `.lym`, named through `internal/lymdirs`, holding the strand GUID, start time, report path, starter (the dobby or the verb), the starting orch's strand and the issue numbers of the listing the agent was started on.
A new verb, `lym board intake start`, starts the agent under a lock around its check and its spawn, and refuses while the intake record names a live strand, naming it.
The verb refuses off the prime's owner machine, since the prime's dobby reads the intake record only there;
the refusal names the owner machine and, as the way forward, asking the prime's orch or the operator there to start it.
Any orch of the hub may run it: the record keeps the strand of the orch that ran it, and the dobby's own start records the prime's orch.

The agent's parent is the orch the intake record names, which receives its creel questions.
Its stencil renders the parent and edit directives the way the judges' stencils do, as `PATTERN-stencil-ownership` asks of a spawned role's stencil,
and the role gets every skill, guard, hook and directive on each engine, as `PATTERN-engine-parity` asks.
The stencil carries the outcome rules the orch's intake fork follows today in `contracts/orchrole/role-intake.md`: a new note, a fold, a close as noise or a close as already fixed, with the same conditions, writes and one-line-per-issue report.
It also requires a final completion line, `done`, written after every other report line and every close retry.
A note the agent splits from a comment records that comment's issue number in its `issues`, as an imported note does (D13, D15).
The orch's intake on the operator's ask runs that verb instead of its own fork, and `contracts/orchrole/role-intake.md` keeps only the orch's part: list, start, and handle the `failed` lines of the `[dobby intake]` line D12 sends.

Rationale: the operator ruled that the dobby, not the orch, runs intake under `full` and spawns its own agent;
one agent for both callers keeps the intake rules in one place.

### D11 — The dobby's intake check

Under `full`, the prime's dobby lists open issues as `lym board intake list` does, through `internal/hubissues`, once per `beam.intake_interval_min` (new key, default 30).
The key is hub-wide, read from the prime's resolved config, and a value below 5 is refused at load, as `beam.halt_chase_min` below 1 is.
A non-empty list starts the intake agent as the verb does; an empty list, an error or a live agent starts nothing, and an error is logged and retried at the next interval.
The dobby keeps the time of its last listing in its state record, so a re-exec inside the interval lists nothing.
It also keeps the set of issue numbers an earlier agent reported as `failed`;
a listing whose open issues are all in that set starts no agent, and an issue leaves the set once a listing no longer shows it open.
`lym board intake start` reads no such set, so the operator's start takes every open issue, the failed ones included.
Bound: at most one listing per interval and one intake agent at a time, both only under `full` in the prime's dobby.

Rationale: the listing costs no model call, so the agent is spawned only when there is work, and an issue whose import keeps failing spawns no agent at every interval.
An imported issue whose close failed is not listed again, since the listing skips every issue a board entry records.

### D12 — The dobby concludes the intake agent and reports it

At every autonomy level, the prime's dobby concludes the agent the intake record names once its strand has ended, read through shuttle, its report ends with the completion line `done`, or its 30-minute timeout has passed:
it stops the strand through shuttle's stop verb, clears the record, and posts one `[dobby intake]` line to the orch the intake record names, naming the notes filed, the entries folded into, the issues closed and each `failed` line.
A report without the completion line counts as no report.
An agent concluded with no report gets a line saying so, naming the agent's start time, so the orch can read the board's intake writes since then, and naming `lym board intake start`;
the agent may have imported or closed some issues before it stopped, and under `full` the next interval lists the issues still open again.

Rationale: the entry asks for one line naming the notes filed and the issues closed;
the record lets a re-exec'd dobby conclude an agent an earlier process started, and the orch's operator-asked intake gets its report the same way.
The completion line keeps a probe tick from stopping an agent that is still writing its report or retrying a close.

### D13 — The dobby mails new bug notes for triage

Under `full`, the prime's dobby finds bug notes, entries of kind note labelled `bug` that are not Sketches, and mails the prime's orch one `[dobby triage]` line listing each new one with its handle, slug, labels and `issues`.
It takes only a bug note whose `beam.autonomy` resolves to `full` through `dobbyengine.LookupAutonomy` over `hubgeom.TaskSettingChain` of the note's slug, which walks the note's board parents up to the prime;
every other bug note stays the operator's and is not mailed.
The dobby keeps a seen set of bug notes in its state record.
A note is new when it reads as a bug note and is absent from the seen set, so a note labelled `bug` after the set was seeded is new.
A dobby with no seen set, on a first run or after its state record is lost or the prime owner machine changed, seeds it on its first triage pass with every bug note the board then holds and mails none of them,
so notes from before then stay the operator's.
A note is listed apart, as left for the operator, when an issue it records in its `issues`, or any comment on such an issue, has an author other than the login of githubclient's token.
The authors are read through `hubissues` by the issue number, never from text the note holds,
so a note that imported an outsider's comment, and a note split from one, are left for the operator.
Beyond the seeded notes, a note enters the seen set only once its send succeeds:
a note whose beam is not at `full`, and one whose send finds no orch strand, stay out of the set and are read again on the next pass, and each note is mailed as new once.
The set keeps with each mailed note the issue numbers its `issues` held when mailed.
On each triage pass the dobby re-reads every mailed note whose `issues` have gained a number that no mailed note held when mailed, as a fold of a new issue adds;
it runs the author check above on those added issues, records the grown numbers once the send succeeds, and posts a `[dobby triage]` line listing the note again,
as left for the operator when an added issue or a comment on it has another author, and for triage otherwise.
A merge of mailed notes into one, as D14's bundle makes, gains no such number and lists nothing again.

`internal/hubissues` gains the author of each issue and each comment, which GitHub's REST issue and issue-comment objects carry as `user.login` (docs.github.com, REST API, Issues), and the token's login, from the authenticated-user endpoint `GET /user` (docs.github.com, REST API, Users, "Get the authenticated user").
Observed 2026-11-30: `gh api user` with the hub's `gh auth` OAuth token returns the authenticated `User` object.
A triage pass whose login does not read, whatever the token's source, mails nothing and adds nothing to the seen set, and the next probe tick tries again.

Rationale: the intake agent's new bug notes and every run's filed bug notes then reach the orch with no operator step;
the operator asked for new bug notes to be taken in, and text an outsider wrote, in an issue or a comment, never starts work on autonomy's own word.

### D14 — Under full the orch starts triaged bug notes as darn light tasks

`contracts/orchrole/role-autonomy.md`'s Full autonomy gains a triage rule for a `[dobby triage]` line:

- The orch takes each listed bug note whose fix fits one darn light run.
- It promotes a note only when each issue in its `issues` is one the latest `[dobby triage]` lines name for that note or for a note merged into it;
  a note that holds any other issue waits for the line that lists it again.
- It bundles notes of the same package into one task: it keeps one, folds the others into it with `lym board merge`, and promotes the kept note.
- It sets the task's recipe to `darn`, its profile to `light` and its `depends_on` to each running or released task that changes the same package, all before it releases the task, so its parent's dobby starts it only as darn light.
- A note whose fix needs more than darn light, a Sketch, a feature, a change of scope, or one the line lists as left for the operator stays a note.
- The orch posts one line to `<shortname>:SLACK` naming the tasks it started and the notes it left, with no `[operator]` prefix.

Bound: the rule lets the orch create tasks only from notes a `[dobby triage]` line lists for triage, only as darn tasks with the profile `light`, and only under `full`.
Under `true` the orch still files no task beyond a merge task.
The rule is held by the role text and review; the board's task guard admits the orch, as it does today.

Rationale: the operator ruled that incoming bugs are triaged and fixed automatically under `full`, and named large starts such as raddle splits as the risky step;
darn light on one bug bounds the work autonomy starts on its own.

### D15 — The board guard bounds the intake agent

The board's task guard refuses a task creation, a promotion and a release from a strand of the intake agent's spawned role, keyed on that role.
A creation or promotion refusal names `"kind":"note"` as the way forward; a release refusal names leaving the release to the orch or the operator.
The run-agent check `IsRunAgentSession` and its other callers stay as they are.

Bound: beyond `lym board intake`, the agent writes the board only with an upsert of a new note that records in its `issues` an issue of the listing the intake record keeps, or an upsert that adds labels to an existing entry and changes nothing else.
So every note the agent files names the issue its text came from, and D13 reads that issue's authors.
The board guard, keyed on the same role, refuses from its strand every other upsert, including a body edit of an existing entry, any `run_settings`, `profile` or `depends_on` write, and `lym board merge`;
each refusal names `lym board intake` as the way forward.
`lym board intake close` from that strand refuses an issue outside the listing the intake record keeps, naming that listing.
The board guard, keyed on the same role, also refuses from that strand a `lym board intake import` whose `into` names an entry of kind task, naming a new note as the way forward,
and an import of an issue outside the listing the intake record keeps, naming that listing.
The intake stencil turns a fold refused because its entry is a task into a new note, as it does a fold refused because its entry is run-held.
Its creel mail and its file edits stay bounded by its stencil's text alone, which sends its questions to its parent and edits no file.

Rationale: the intake strand's name carries no slug, so the guard as it stands would let it create, promote or release a task;
and since an outsider's issue text now reaches an agent started with no operator step, each board write that text could steer is refused by code, not prompt text.

### D16 — The glossary names the intake agent and who makes a task

`internal/heddleengine/glossary.md` gains the line:
**intake agent**: the agent the dobby, or the orch on the operator's ask, starts to take the hub repository's open issues onto the board as notes or folds, or close them. Never: intake fork.

Its `task` line becomes:
**task**: an entry a run works; only the operator makes or promotes one, or the orch under full autonomy from a bug note the dobby's triage lists. Never: card, job.

Rationale: the intake agent is a new term, and D14 changes who may make a task.

### Added after Discussion (parent, 2026-11-30): Intake folds never reach a task

Decision: D15 adds: the board guard, keyed on the intake role, refuses from the intake strand a lym board intake import whose into names an entry of kind task, naming a new note as the way forward, and refuses an import of an issue outside the listing the intake record keeps, naming that listing. D13 adds: the dobby keeps with each mailed note the issue numbers it held when mailed, and a triage pass that finds a mailed note carrying a newer issue rechecks that issue's author before the orch acts on the note.

Rationale: Round 2 BLOCKING d15-intake-fold-carries-outsider-text: under full an outsider's issue can be folded into a released task or a mailed bug note with no operator step. The narrower reading closes the fold path rather than widening what intake does.

## Constraints

- Root cause of issue #319 (bug): the arbiter call ran inside a long-lived run driver whose binary predated `bc7ba275d` (landed 09:55 +01:00), which changed `loom-template-arbiter` and `bouncer-fragment-decision`.
  Evidence, from the hub's log archive and trace logs: stencilstore drift messages for exactly those two stencils at 09:57;
  no `loom: arbiter spawn` line for either failed attempt, though there is one for attempts at 09:38 and 10:23;
  and a `sheddriver: drive: handing the run back` line within about a second of each attempt's `spawned_at`.
  In `internal/shedarbiter/call.go` the attempt record is written before `shedarbiter.Prompt` renders, and `stencilstore.NewerBoardCopyError` is the render's refusal of a board copy a newer build wrote, so the render failure fits every observation.
  Unknown: the refusal's text, since the drive reports were not kept and the logs do not carry it.
  D2 and D3 hold whatever the render error was: D2 for any render failure, D3 for the newer-copy refusal.
- The existing chase (`eba83180a`) chases `settle: orch` halts, dead drivers past the respawn cap and unanswered creel questions after `beam.halt_chase_min`, on wall-clock intervals.
  This task adds kinds and D9's precedence, under which a chase of a severe kind covers every later stall at its key while its stall stands and a chase of a slow kind covers only slow ones;
  it changes nothing else in those three.
- `PATTERN-daemon-wakeups`: every new check runs on the dobby's existing probe tick or its own interval inside the loop; no new loop or ticker.
- `PATTERN-github-auth`: the dobby reaches GitHub only through `internal/hubissues`, which authenticates through `internal/githubclient`; the intake agent closes issues only through `lym board intake`.
- Darn's default profile is `light` (`lym board profiles`, 2026-11-30: `"defaults":{"darn":"light",…}`).
- The timing report groups a recipe's rows into phases (`internal/reportengine/timingspans.go`) and medians each phase's per-run seconds over landed runs with machine sleep removed (`reportengine.ComputeTiming`, whose `TimingReport.Phases` holds one `reportengine.PhaseMedian` per phase); it has no per-row median.
- `hubissues` records no issue or comment author today (`internal/hubissues/hubissues.go`).
- The drive's hand-back writes the driver park marker after every hand-back but a friction-failed done (`internal/sheddriver/drivehandback.go`, `handBackRun`), and the plan-ahead record's `parked` mark is written only by the `Ahead-Await` and `Dependency-Await` rows (`internal/loomshed/dependencyawait.go`).

## Auto-mode assumptions

- D1: new stall kinds run under `true` as well as `full`.
- D4: an arbiter stall needs the driver lock released and no live arbiter strand, waits out the driver start grace, and is then chased at once.
- D7: the gate-hold chase replaces the notice for a run whose autonomy is on.
- D8: the row bound comes from phase medians over a 30-day window, with constants rather than config keys.
- D9: idle and overrun stalls are chased but never posted as severe, and their chase covers no stall of a severe kind.
- D10: the orch's operator-asked intake moves onto the intake agent too, and any orch of the hub may start it.
- D11: the intake interval's default, and a value below the floor refused at load.
- D13: triage takes only bug notes absent from its seen set, which a first pass seeds with every bug note then on the board, under a beam at `full`, and leaves notes carrying an outsider's issue or comment to the operator.

## Open risks

None.

## Acceptance criteria

- D2: a tier0 test in `internal/shedarbiter` drives a call whose prompt render fails and checks that no attempt record exists afterwards and the next call still has the full spawn budget;
  it fails on the merge base, where the call leaves `attempt.json` with an empty `strand_guid`.
- D3: a tier0 test in `internal/sheddriver` has the arbiter seam return an error wrapping `stencilstore.NewerBoardCopyError` at an awaiting review escalation and checks that the driver hands over to the on-disk build with the stop's class `stale-build` and no halt counted at the row;
  a second case does the same through the tackler, and a third, with the hand-over already recorded in the settle records under the same build at that awaiting stop, checks that the driver hands back.
  It fails on the merge base, where the driver hands back.
- D4: a tier0 test in `internal/dobbyengine` checks that an attempt at the current stop key with an empty `strand_guid` and no driver lock is chased once the start grace of awake time has passed and not before,
  that the same attempt with the lock held is not, that the same attempt beside a live strand of the arbiter role is not, that an attempt past its deadline with no live strand and no lock is chased, and that an attempt at an earlier stop key is not.
- D5: a tier0 test checks that a halt with no `settle:` stamp, no driver lock and no live arbiter is chased after `beam.halt_chase_min`, that each settling action holds it unchased, and that halts stamped `settle: orch` or `settle: operator` are not D5's.
  Its rows: a halt whose driver died before tracking its stop, left with only the driver park marker, is chased;
  a restep or network-failure halt left with no stamp is chased;
  a D3 hand-over whose successor failed to spawn is stamped and is not D5's;
  an awaiting escalation the arbiter refuses, relayed and handed back with no stamp, is chased;
  a hand-back after D3's hand-over failed on an unreadable on-disk build is chased;
  a halt at a row the wait reminders read as a wait is chased.
- D6: a tier0 test checks that the idle condition opens a stall after the quiet window and is chased `beam.halt_chase_min` of awake time after that and not before,
  that a recorded machine sleep inside either span does not count, that the plan-ahead record's `parked` mark, `Beam-Await` and the raddle split approval hold it off, and that a zero quiet window sends no stall.
- D7: a tier0 test checks that a gate hold past the gate-hold bound and a running verify marker past `beam.gate_hold_min` of awake time since its `Started` are chased, and a hold within its bound is not;
  that a `beam.gate_hold_factor` of 0 sends no gate stall and still sends the verify stall;
  and that a run whose autonomy is `true` gets the chase and no gate-hold notice, while one at `false` gets the notice, and one whose chase is held by a pause gets the notice;
  and that a hold past its bound under `true` sends exactly one line, the chase.
- D8: a tier0 test checks the bound for a phase with 5 or more landed runs in the 30-day window, the 60-minute floor, the 180-minute fallback for a thin phase and for a recipe with no phases, that a declared wait, `Beam-Await` and the raddle split approval are not chased, that medians kept in the state record are reused after a restart until they are 6 hours old, and that a failed computation keeps the previous medians.
- D1, D9: a tier0 test checks that a run with an arbiter stall chased at a stop key gets no later `settle: orch` chase at that key, that a chased stall is not chased again after a dobby restart, that under `full` a D4 stall is posted as severe one interval after its chase while D6 and D8 stalls never are, and that a pause holds a chase.
  Its rows also cover: a D6 chase at a row followed by a question stall, and a D6 chase followed by a D7 stall, each still chased and, under `full`, posted as severe;
  a D4 stall that ends, followed by a stall of a slow kind at the same key, which is not chased;
  a D4 stall that ends, followed by a D5 stall at the same stop key, which is chased;
  a D7 chase at a row, a question stall opened under it, and the D7 stall ending, after which the question is chased and, under `full`, posted as severe;
  and a new kind's chase measured on awake time across a recorded sleep.
  Review: each chase line names the run, what is stuck, since when and the orch's action D9 gives its kind, and `contracts/orchrole/role-autonomy.md`'s Chases section names each new kind with that action.
- D10: a tier2 test starts the intake agent through `lym board intake start` against a stand-in engine, checks the intake record names its strand and the starting orch, and checks that a second start while it is live is refused naming the live strand;
  a further case checks that the verb refuses off the prime's owner machine, naming that machine and asking the prime's orch or the operator there to start it.
  The intake agent's seat joins the production seat tables that `internal/shuttleparity`'s tier0 parity tests prepare on both engines, so its launch manifests are compared.
  Review: the intake stencil carries every outcome rule `contracts/orchrole/role-intake.md` gave the fork, renders the parent and edit directives and requires the completion line, and that file keeps only the orch's part.
- D11: a tier0 test checks that under `full` a non-empty listing starts one intake agent, that an empty listing, a listing error, a live agent, the level `true` and a dobby other than the prime's start none, that the listing runs at most once per interval, also across a dobby re-exec, and that a listing whose open issues all failed before starts no agent.
  A tier0 config test in `internal/dobbyengine` checks the default of 30 and that a value below 5 is refused at load.
- D12: a tier0 test checks that the dobby concludes an agent the intake record names once its report ends with the completion line, stops its strand and posts the `[dobby intake]` line with a note, a fold, a close and a `failed` line to the orch the record names;
  that a report without the completion line on a live strand is not concluded;
  that it does so for an agent the verb started under the level `true`;
  that a restarted dobby concludes an agent an earlier process started;
  and that an agent past its timeout with no report gets the no-report line naming its start time.
- D13: a tier0 test checks that a bug note absent from the seen set is mailed once, and a Sketch and a note of another type are not,
  that a dobby with no seen set mails none of the bug notes on the board at its first pass, and a note labelled `bug` after that pass is mailed,
  that a note from an issue by another author, a note whose issue is token-authored but carries an outsider's comment, and a note split from such a comment are listed as left for the operator,
  that a mailed note that later gains an outsider's issue is listed again as left for the operator, and that a merge of two mailed notes lists nothing again,
  that a bug note under a beam at `true` is not mailed and is mailed once its beam reads `full`, that a send finding no orch strand leaves the note owed, that a pass whose token login does not read mails nothing and adds nothing to the seen set,
  and that a restarted dobby does not mail a note again.
- D14: Review: `contracts/orchrole/role-autonomy.md`'s Full autonomy states the triage rule with its bundle, chain, recipe-and-profile-before-release and left-for-the-operator cases, and promotes a note only when each of its `issues` is one the latest `[dobby triage]` lines name for it or for a note merged into it;
  the `true` rules still let the orch file no task beyond a merge task.
- D15: a tier0 test in `internal/boardengine` checks that the task guard refuses a creation, a promotion and a release from the intake role's strand name, each naming its way forward, and still admits the orch's;
  that from the intake role's strand an upsert of a new note recording a listed issue and a labels-only addition to an existing entry pass, while a new note recording no listed issue, a body edit of an existing entry, a `run_settings`, `profile` or `depends_on` write and a merge are refused naming `lym board intake`;
  and that from that strand `lym board intake close` refuses an issue outside the recorded listing,
  and `lym board intake import` refuses a fold into a task, naming a new note, and an issue outside the recorded listing, naming that listing.
- D16: Review: `internal/heddleengine/glossary.md` holds the intake agent line and the changed task line D16 gives.

## Notes for the plan writer

- The stall chase's entry and per-run work sit in `internal/dobbyengine/severe.go`; its deps are wired in `internal/beamcli/dobbydeps.go`.
- The judges' spawn seam in `internal/sheddriver/agentshuttle.go` is the precedent D10's spawn can follow.
- `lym board merge` folds entries in one atomic write, which D14's bundle uses.
- D4's and D5's live-arbiter check needs a shuttle lookup of a run's strands by role, which shuttle has no form of today; read how `internal/shuttleengine` records a strand's run and role before adding it.
