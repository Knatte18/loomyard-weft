---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:69
    summary: "D5's trigger is wrong both ways. It counts a park mark as a declared wait, and every driver hand-back parks the run (drivehandback.go:199, `return d.Park(d.ReportPath)`), so a handed-back halt is never D5-chased. That covers the #319 path for render errors other than the newer-copy refusal and a D3 hand-over whose successor spawn fails. With that park excluded, D5 would chase every planned awaiting stop instead: classOf gives class \"\" to an awaiting stop that is no review escalation, and recordHalt then records no settle stamp, so relay stops and the raddle split approval read as unsettled halts."
    fix: "Rewrite D5's condition in decision-record.md. A declared wait excludes the park the drive's hand-back writes, and counts only a recipe's planned park (Ahead-Await or Dependency-Await) or runfsm's Parked state. An unsettled halt is a halted run with no settle stamp whose stop report or stop record shows a hand-back that was not by design, meaning its tracked class is not the empty awaiting-by-design class. Alternatively D5 names the awaiting rows that are waits by design (the raddle split approval, a relay stop) and exempts them. Update AC D5 to match: a handed-back unstamped halt with only the hand-back park is chased, a D3 hand-over whose successor failed to spawn is chased, a planned awaiting relay stop is not, and the raddle split approval wait is not. Unverified: the exact field that tells a hand-back park from a recipe park. The plan writer reads it from loomshed's park writers."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:117
    summary: "D9's one-chase-per-key precedence silences stalls that can go severe. Once a D6 or D8 chase fires at a row, a later question stall, dead-driver stall or D7 gate stall at that row is covered and never chased. D6 and D8 never go severe, so the later stall gets no severe post either. This breaks the Goal (no run stalls silently), the role's promise that lym posts an unanswered question as severe, and the Constraint and Scope Out lines saying the three existing kinds change in nothing else."
    fix: "In D9, limit precedence so a covered stall is only one whose kind is the same or less serious. A stall of a severe-capable kind (question, driver, D4, D5, D7) is still chased and laddered after a D6 or D8 chase at the same key. Alternatively, apply the one-chase rule only among severe-capable kinds. Reword the Constraint bullet on eba83180a and the Scope Out line to say exactly what precedence changes for the existing kinds. Add to the D1/D9 acceptance bullet a case where a D6 chase at a row is followed by a question stall and then a D7 stall at that row, and each is still chased and, under full, posted as severe."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:160
    summary: "D13's author check reads only a note's issue author. The intake rules D10 carries over import an issue's comments into the entry body and split a comment into its own note, and hubissues records no comment author (hubissues.go IssueComment). So an outsider's comment on an issue filed with lym's own token becomes a bug note that D13 lists as trusted and that D14 starts as a task. That breaks D13's stated bound that an outsider's issue never starts work."
    fix: "Extend D13 in decision-record.md. hubissues also records each comment's author (`user.login` on the REST issue-comment object), and a note is left for the operator when any issue it carries, or any comment imported into it or split into it, has an author other than the token's login. A note the intake agent split from a comment carries that comment's issue number and author, so the check can read it. Add an AC D13 row: a note whose issue is token-authored but carries an outsider's comment, and a note split from such a comment, are both listed as left for the operator."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:118
    summary: "D9's covered marker has nowhere to live. severeRun rebuilds the stall memory each tick from current readings (severe.go:239-259), so a stall leaves the memory once its condition lapses. A D4 stall that ends when the orch's resume takes the driver lock is forgotten, and a hand-on at the same key then gets a fresh settle: orch chase."
    fix: "Add to D9 that the dobby state record keeps the chased keys per run, by stop key or by row, in the run's severe memory. A key stays there until the run's stop key or row moves on, and the key stays recorded after the stall that covered it has ended. Add a row to the D1/D9 acceptance test: a D4 stall ends, a later stall of a less serious kind opens at the same key, and that stall is not chased."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:81
    summary: "D6 and D8 say their time is measured less machine sleep and pauses. Yet they join the existing chase, whose chase and severe intervals run on wall-clock now.Sub(from) (severe.go:421 and :431). So after a laptop sleep a stall is chased, and under full posted, as soon as the machine wakes. The record does not say the chase clock changes."
    fix: "State in D9 (or D1) which clock the chase and severe intervals of the new kinds run on. Either all chase intervals, the new kinds' included, use pauserecord.AwakeSince with the state record's sleeps, as gatehold.go does, or the new kinds keep wall-clock intervals and D6 and D8 drop the less-machine-sleep wording for the chase step. Add a D6 acceptance row covering the chosen clock across a recorded sleep."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:99
    summary: "D8's bound does not measure a row's usual time. The phase median it cites sums every row of the phase per run: tapestry's webster phase holds Describe, every Webster card, every Code-Bouncer round and the drift rows (timingspans.go jacquardPhaseTable). So three times it is many times one row's time. The record also leaves the ComputeTiming window (opts.Since) unstated. It cites `reportengine.PhaseMedian`, which is a struct type, not the computation. And only tapestry, jacquard, darn and hardener have phase tables (runs.go:27), so every other recipe always takes the 180-minute fallback."
    fix: "Revise D8 in decision-record.md. State that the bound is three times the per-run sum of the phase holding the row, a deliberately coarse ceiling, and that the fallback is the rule for recipes runRecipes does not select (motif, raddle, batten, pawl, arras, sampler). Alternatively, compute a per-row median from the same timed rows. Name the computation as `reportengine.ComputeTiming` reading `TimingReport.Phases`, and state the window it is called with, for example the last 30 days of landed runs, with the figure recorded as a named constant. Add the window and the recipe coverage to AC D8."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:73
    summary: "D5's declared waits, which D6 and D8 reuse, miss legitimate long waits. The wait-reminder rows are only PR-Review and Sampler-Session (dobbydeps.go:969). A pawl run at Beam-Await waits on its members by design, and a raddle run waits for the operator's split approval, which role-autonomy says is no halt the orch settles. Both are running with idle agents and no park, so D6 chases them and tells the orch to hold the run, and D8 chases them after 180 minutes."
    fix: "Extend D5's definition of a declared wait so it also names the running rows that wait by design: Beam-Await, and the raddle split-approval wait. State that D6 and D8 never chase a run at one. Add both to the D6 and D8 acceptance rows as cases that are not chased. Unverified: the raddle approval wait's row name, which the walkthrough lens read at loomcli/raddleverbs.go:131."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:159
    summary: "D13 lists bug notes board-wide under the prime's full level, and D14's task is then started by its parent beam's dobby. A note filed by a run under a sub-beam whose beam.autonomy resolves to true or false is therefore promoted and started under a level that forbids it. That contradicts Scope Out (no triage under true or false)."
    fix: "Add to D13 that triage lists only bug notes whose parent beam's beam.autonomy resolves to full, read through dobbyengine's per-task lookup, and leaves every other bug note to the operator. Add an AC D13 row: a bug note under a sub-beam at true is not mailed."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:185
    summary: "Under full, any issue an outsider opens now spawns the intake agent with no operator step, and the issue text reaches it. The only code bound the record gives is D15's create, promote and release guard. The agent can still close any issue, upsert other entries' run_settings, profile, depends_on or body, run lym board merge and post creel mail, and only prompt text forbids those (role-intake.md). The rubric's attack-surface rule asks each new edge to state what it can let through and what bounds it."
    fix: "Add a Bound paragraph to D10 or D15. It states what the intake agent can do beyond the intake verbs, and which of those the board guard refuses from the intake role's strand, keyed on that role as D15 is. At minimum: any upsert other than a note, or the labels of an entry the agent just folded into; a merge; and a run_settings, profile or depends_on write. Each refusal names `lym board intake` as the way forward. State that closes are bounded to the issues of the listing the agent was started on, or record why that bound is not needed. Extend AC D15 with the added refusals."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:163
    summary: "D13 rests on the token's login from the authenticated-user endpoint, with no pin for how that endpoint behaves across the token sources githubclient takes (GH_TOKEN, GITHUB_TOKEN, cache, gh auth token). It also does not say what triage does when the login does not read. The rubric counts an unpinned tool fact as a finding."
    fix: "Record in D13, or in Constraints, the observed result of `GET /user` for the hub's token kind (a recorded `gh api user` output, or the GitHub REST docs page for the authenticated user, naming the token kinds it serves). State that a login that does not read leaves every listed note for the operator for that triage pass. Add that case to AC D13."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:149
    summary: "D12 concludes the intake agent once its report file exists. The agent writes that file with no completion signal and may still be retrying a failed close payload after it. So a probe tick can stop the strand mid-write or mid-retry and post a partial report."
    fix: "Change D12 to conclude when the strand has ended, read through shuttle, or when the report holds a final completion line the stencil requires, or at the 30-minute timeout. Add an AC D12 row: a report without the completion line, on a live strand, is not concluded."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:131
    summary: "`lym board intake start` has no machine or orch bound. Run by an orch off the prime owner machine, it writes the intake record to that machine's .lym, which the prime's dobby on the owner machine never reads. The agent is then never concluded or reported. Run by a non-prime orch, D12's line goes to the prime's orch, not the one that asked."
    fix: "Add to D10 that the verb refuses off the prime's owner machine, naming the owner machine as the way forward. State whether a non-prime orch may run it. Either the intake record keeps the starter's orch and D12 posts to it, or the verb refuses outside the prime's orch. Add both refusals to AC D10."
  - id: F13
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:61
    summary: "D4 chases at once an attempt with an empty strand_guid and no driver lock. But a driver that dies between Shuttle.Start and recordStartedArbiter (call.go:270-275) leaves exactly that, beside a live arbiter that may edit and commit. Batten's respawn takes the lock moments later. The orch is then told to settle a stop that a live arbiter or the respawned driver is still settling. The driver-dead notice has driverStartGrace for this gap, and D4 has none."
    fix: "Add to D4 a grace before the chase, the same as the driver-dead notice's start grace on awake time, during which a respawned driver's lock holds the stall off. Also add a check that no live arbiter strand of the run exists, read through shuttle by the run's arbiter strand name, before chasing. Add an AC D4 row: an empty-guid attempt with a live arbiter strand is not chased."
  - id: F14
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:142
    summary: "D11's bounds leak. An issue whose import wrote the board but whose close failed twice stays open with a failed line. Later imports print recorded and the rules re-run no close, so the issue is listed every interval forever, spawning a model agent and repeating the failed line. The record also does not say where the last listing time is kept, so a dobby re-exec may list again at once."
    fix: "Add to D11 that the dobby keeps the last listing time and the set of issue numbers a previous agent reported as failed in its state record. A listing whose open issues are all in that set starts no agent. The set is cleared for an issue once it closes or the operator runs `lym board intake start` by hand. Add both to AC D11: no agent for an all-failed listing, and no listing on re-exec inside the interval."
  - id: F15
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:161
    summary: "D13's watermark plus mail-once can lose bug notes. A note created before the watermark and labelled bug later is never listed. The record does not say whether a send that finds no orch strand marks the note as mailed. And a line the orch loses is never repeated. Each breaks the Goal that new bug notes reach the orch."
    fix: "State in D13 that a note counts as new when it first reads as a bug note after the watermark, by its first sighting rather than its created time. State that a note is marked as mailed only when the send succeeds, so ErrNoOrchStrand leaves it owed. Add both cases to AC D13."
  - id: F16
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:129
    summary: "D10 adds a new spawned role and stencil but leaves out three things. It does not name the intake agent's parent, where its creel questions go. It does not say that its stencil renders the parent and edit directives, which PATTERN-stencil-ownership requires of a spawned role's stencil. And it does not say the role gets every skill, guard, hook and directive on each engine, compared through the launch manifests, as PATTERN-engine-parity requires. No acceptance criterion covers either."
    fix: "Add to D10 that the intake agent's parent is the prime's orch, and that its stencil renders the parent and edit directives the way the judges' stencils do. Add to D10's acceptance bullet the engine-parity launch-manifest check for the new role, at the tier the existing parity test runs. Unverified: the parity test's package and tier, which the plan writer reads."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:63
    summary: "D4 says its stall key carries the attempt number, so a later attempt is a new stall. D9 says one chase per stop key and records a later stall there as covered. Settle also reuses the attempt for the same key (call.go:140-145). The clause is inert and contradicts D9."
    fix: "Either drop the attempt-number sentence from D4, or state in D9 that a D4 stall at a later attempt is exempt from precedence, and add that case to the D1/D9 acceptance row."
  - id: F18
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:93
    summary: "D7's rationale says a second bound would send two lines for one hold. Yet D7 keeps the gate-hold notice and adds a chase at the same condition and bound, so one hold still sends a [dobby notice] and a [dobby chase] line."
    fix: "Either state in D7 that the chase replaces the notice for a driven run whose autonomy is on, with the notice kept for runs whose autonomy is off, or reword the rationale to say both lines go and why."
  - id: F19
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:90
    summary: "D7 applies the gate-hold bound to a running verify marker, but verifytree.Marker carries no tier, so the factor-times-tier-timeout bound has no input for it. The record also does not say whether beam.gate_hold_factor 0, which turns the notice off (gatehold.go:73), turns the stall off too. Nor does it say whether a verify marker's age counts from Started or WaitStarted."
    fix: "State in D7 that a verify marker's bound is beam.gate_hold_min minutes on awake time from the marker's Started, that a factor of 0 turns the gate stall off as it does the notice, and that the verify stall stays on. Add the verify case to AC D7."
  - id: F20
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:80
    summary: "D6 gives two bounds: held for beam.halt_chase_min, and the notice's quiet window applies too. It does not say which starts the stall or whether they add up."
    fix: "State in D6 that the stall opens when the quiet condition first holds, after the quiet window, and is chased beam.halt_chase_min after that. A zero quiet window sends no stall. Add the timing to AC D6."
  - id: F21
    severity: LOW
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:53
    summary: "D3's bound (no second hand-over at the same stop key under the same build) reads like the existing facts.HandedOver check. But that check is computed only for binaryEligible stops (drive.go:1018-1024), and an awaiting review escalation is not one."
    fix: "State in D3 that the judge-error path reads the settle records itself through `handedOver` against the on-disk build's label before it hands over, since facts.HandedOver is not computed at an awaiting stop."
  - id: F22
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:152
    summary: "D12 says an agent that left no report leaves its issues open. That is false for an agent stopped at its timeout after it had already imported or closed some issues, and the no-report line then names none of that work."
    fix: "Reword D12 so a no-report agent's issues still open are listed again, and say the line names the agent's start time so the orch can read the board's intake writes since then."
  - id: F23
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:187
    summary: "D15's refusal names kind note as the way forward for a release too, but a release of an existing task has no note-filing way forward. Today's guard has no release check (taskguard.go:34-52), so this refusal is new."
    fix: "State in D15 that the release refusal names its own way forward: leave the release to the orch or the operator."
  - id: F24
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:249
    summary: "D11 adds beam.intake_interval_min with default 30 and floored at 5. It does not say whether a lower value is clamped or refused at load, which LoadConfig does for halt_chase_min below 1. AC D11 does not check the default or the floor."
    fix: "State in D11 whether a value below 5 is refused at load, as LoadConfig refuses beam.halt_chase_min below 1, or clamped to 5. Add to AC D11 a dobbyengine config row checking the default and the floor behaviour."
---

### [BLOCKING] D5's trigger never fires on a handed-back halt, and would fire on planned waits

**Location:** `_lym/discussion/decision-record.md:69`
**Issue:** `handBackRun` parks the run after every hand-back (`internal/sheddriver/drivehandback.go:150-153`, `:199`), and `handOver` leaves the park too.
D5 counts a park mark as a declared wait, so the halts it exists for are never chased.
That includes the #319 path for any render error other than the newer-copy refusal (D2 leaves no attempt for D4) and a D3 hand-over whose successor fails to spawn.
If the hand-back park is excluded, every planned awaiting stop instead has class `""` (`classOf`, "a wait by design"), and `recordHalt` records no halt facts for it (`stopidentity.go:255`).
Those stops then read as unsettled halts, including the raddle split approval that the role file says is no halt the orch settles.
Raised by the bound-breaker, interactions and existing-paths lenses.

### [BLOCKING] D9's precedence silences stalls that can go severe

**Location:** `_lym/discussion/decision-record.md:117`
**Issue:** A D6 or D8 chase at a row covers a later question, dead-driver or D7 stall at the same row.
That stall is never chased, and since D6 and D8 never go severe it gets no severe post either.
This contradicts the Goal, the role's promise that an unanswered question is posted as severe, and the Constraint and Scope Out lines that leave the three existing kinds unchanged.
Raised by the interactions, bound-breaker and walkthrough lenses.

### [BLOCKING] An outsider's comment bypasses D13's author check

**Location:** `_lym/discussion/decision-record.md:160`
**Issue:** D13 checks only the issue author.
The intake rules import comments into the entry body and split a comment into its own note, and `hubissues.IssueComment` records no author.
An outsider's comment on a lym-filed issue therefore becomes a trusted bug note that D14 starts as a task.
Raised by the interactions and bound-breaker lenses.

### [MEDIUM] D9's covered marker does not outlive the stall that covered it

**Location:** `_lym/discussion/decision-record.md:118`
**Issue:** `severeRun` rebuilds the stall memory every tick (`severe.go:239-259`), so a key leaves the memory once its stall lapses, and a later stall at the same key is chased again.

### [MEDIUM] D6 and D8 claim sleep-free timing on a wall-clock chase

**Location:** `_lym/discussion/decision-record.md:81`
**Issue:** `chaseStall` measures its intervals with `now.Sub(from)` (`severe.go:421`, `:431`), not awake time, so a stall is chased on waking from a sleep.

### [MEDIUM] D8's bound is a phase sum, with its window and symbol unstated

**Location:** `_lym/discussion/decision-record.md:99`
**Issue:** A phase median sums every row of the phase per run, so the bound is far above one row's usual time.
The `ComputeTiming` window is unstated, `reportengine.PhaseMedian` is a struct, and only the four recipes in `runRecipes` have phases.
Raised by the walkthrough and bound-breaker lenses.

### [MEDIUM] Declared waits miss Beam-Await and the raddle split approval

**Location:** `_lym/discussion/decision-record.md:73`
**Issue:** The wait-reminder rows are only PR-Review and Sampler-Session (`internal/beamcli/dobbydeps.go:969`), so D6 and D8 chase runs that wait by design.
Raised by the walkthrough and bound-breaker lenses.

### [MEDIUM] Triage starts tasks under beams whose autonomy is not full

**Location:** `_lym/discussion/decision-record.md:159`
**Issue:** D13 reads only the prime's level but lists notes board-wide, and D14's task is started by its own beam's dobby.
Raised by the interactions and bound-breaker lenses.

### [MEDIUM] The intake agent's powers beyond create, promote and release are unbounded

**Location:** `_lym/discussion/decision-record.md:185`
**Issue:** Outsider-written issue text now reaches an agent started with no operator step.
Only prompt text stops it from closing any issue or upserting other entries' `run_settings`, `profile`, `depends_on` or body (`store.go` `UpsertPayloadKeys`).

### [MEDIUM] The token login behind D13 is unpinned

**Location:** `_lym/discussion/decision-record.md:163`
**Issue:** No recorded result or documentation pins how `GET /user` behaves across githubclient's token sources, and the read-failure path is unstated.

### [MEDIUM] D12 concludes on a report file's mere existence

**Location:** `_lym/discussion/decision-record.md:149`
**Issue:** The agent may still be writing the report, or retrying a close, when a probe tick sees the file.
Raised by the interactions and walkthrough lenses.

### [MEDIUM] The intake verb has no owner-machine or orch bound

**Location:** `_lym/discussion/decision-record.md:131`
**Issue:** Run off the prime owner machine, the verb writes an intake record the prime's dobby never reads; run by a non-prime orch, its report goes to the prime's orch.
Raised by the bound-breaker and interactions lenses.

### [MEDIUM] D4 chases with no grace across a driver death mid-spawn

**Location:** `_lym/discussion/decision-record.md:61`
**Issue:** A driver that dies between `Shuttle.Start` and `recordStartedArbiter` leaves an empty-guid attempt beside a live arbiter, and D4 chases it at once.
Raised by the bound-breaker and walkthrough lenses.

### [MEDIUM] D11 can spawn an agent every interval for a permanently failing issue

**Location:** `_lym/discussion/decision-record.md:142`
**Issue:** An issue imported but never closed is listed forever, and the record does not say where the last listing time lives.
Raised by the walkthrough and bound-breaker lenses.

### [MEDIUM] D13 can lose bug notes

**Location:** `_lym/discussion/decision-record.md:161`
**Issue:** The record misses three cases: a note relabelled `bug` after the watermark, a send that finds no orch strand, and a line the orch loses.

### [MEDIUM] D10's new role leaves out its parent, directives and engine parity

**Location:** `_lym/discussion/decision-record.md:129`
**Issue:** `PATTERN-stencil-ownership` requires a spawned role's stencil to render the parent and edit directives, and `PATTERN-engine-parity` requires each role's launch to match across engines by test.
D10 names neither, and names no parent for the intake agent's questions.

### [LOW] D4's attempt-number key contradicts D9

**Location:** `_lym/discussion/decision-record.md:63`
**Issue:** Under D9, a later attempt at the same stop key is covered, so the attempt-number key changes nothing.
Raised by the interactions and walkthrough lenses.

### [LOW] D7's rationale says it avoids two lines for one hold, yet it sends two

**Location:** `_lym/discussion/decision-record.md:93`
**Issue:** The notice stays and a chase is added at the same bound.

### [LOW] D7's verify-marker bound has no input

**Location:** `_lym/discussion/decision-record.md:90`
**Issue:** `verifytree.Marker` has no tier, and the record does not say what a gate-hold factor of 0 does to the stall.
Raised by the existing-paths, bound-breaker and walkthrough lenses.

### [LOW] D6 states two bounds without saying how they combine

**Location:** `_lym/discussion/decision-record.md:80`
**Issue:** D6 gives the quiet window and `beam.halt_chase_min` without saying which starts the stall or whether they add up.
Raised by the bound-breaker and walkthrough lenses.

### [LOW] D3's repeat bound needs its own settle-record read

**Location:** `_lym/discussion/decision-record.md:53`
**Issue:** `facts.HandedOver` is computed only for `binaryEligible` stops, and an awaiting escalation is not one.

### [LOW] D12's "issues stay open" is false after partial work

**Location:** `_lym/discussion/decision-record.md:152`
**Issue:** An agent stopped at its timeout may already have imported or closed some issues.

### [LOW] D15's release refusal names the wrong way forward

**Location:** `_lym/discussion/decision-record.md:187`
**Issue:** Filing a note is no way forward for a release.

### [LOW] D11's new key leaves its floor behaviour and check unstated

**Location:** `_lym/discussion/decision-record.md:249`
**Issue:** D11 does not say whether a value below the floor is clamped or refused at load, and AC D11 checks neither the default nor the floor.
