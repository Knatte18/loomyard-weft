---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:137
    summary: "D5 states as existing a typed landing-halt kind that landingshed does not have, and names no durable carrier for it; landing halts today are reason strings sorted by prefix, and the Auto-mode line's 'halt kinds landingshed lists' is false."
    fix: "In D5 (decision-record.md:137), say the landing-halt kind is new: landingshed sets it at each halt site it names (runner crash, memory-pressure stop, gate config refusal, budget-only failures, spent fixer, moved remote ref, lock record not naming the run, owner halt), and it is persisted beside the run's status (a field of the run state the driver's stop is built from, today built in internal/sheddriver/driverules.go:158 from the reason text through landingshed.HandsBack) so a restarted driver reads it. Rewrite the Auto-mode assumption at decision-record.md:242 to 'D5: the transient set is the writer's pick from the halt kinds D5 introduces.' Unverified: the exact run-state struct the kind joins; the fixer names the carrier by role, not by field name."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:138
    summary: "D5 re-runs a budget-only landing halt, overriding landingshed's documented rule that such a halt gets no rerun because cutting tests to a time is the writer's design call the parent settles, and the record neither addresses the rule nor bounds landing a package that passes its budget only on the second try (PATTERN-test-speed)."
    fix: "Choose one in D5 (decision-record.md:137-138): (a) drop budget-only failures from the transient set, leaving the memory-pressure stop, and cut the budget-only sentence from D5's rationale; or (b) keep it, state in D5 why a budget-only halt under load is transient and what keeps an over-budget package from landing (for example: the re-run lands only when the re-run's gate reports no package over budget, and a package over budget on both runs is handed back), and add a Review acceptance bullet that internal/landingshed/doc.go's budget-only paragraph says a run at full takes one re-run. Option (a) is the smaller change."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:56
    summary: "A batched event can be lost with no trace: D1 clears a batched landing's owed line at once, but today the landing hub event is written only after the notice posts (dobbyengine/landnotice.go:176-183), a failed hub-event append is logged and dropped, and D1 does not say whether the flush mark advances when the flush's creel post fails."
    fix: "In D1 (decision-record.md:56 and :63-65), state: a batched landing records its landing-class hub event when its owed line is cleared, and the owed line is cleared only once that append succeeded, otherwise the notice stays owed and posts as today; the flush's mark advances, and its ids count as reported, only after its creel post went out, so a failed post is retried on the next tick. Add to the D1 acceptance test a row where the flush post fails once and the next flush lists the events."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:63
    summary: "D1's claim that reading from the mark less one interval reports a late-committed event once rests on lateness under one interval, which nothing pins: hub events are stamped under the board lock and committed at once on their machine, so a late line comes only from another machine's push and replay, bounded by that machine's push, not by beam.report_batch_min."
    fix: "In D1 (decision-record.md:63-65), replace the one-interval overlap with a rule that does not depend on push lag, for example: the mark holds every id reported within report.event_retention_days, and each flush lists every event of its scope since the dobby's start or the retention bound whose id the mark does not hold. Cite internal/hubevents/doc.go (Appends: stamp under the lock, commit at once, failed commit left to the pusher; Replay: merge by line id) as the evidence. Keep the acceptance row for a late event, and make its late event another machine's line merged by replay."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:61
    summary: "D1's flush scopes events by the event's slug looked up on the board, but D9's triage outcomes are lym-settle events with no run behind them: today's triage and intake events carry an empty slug (dobbyengine/triage.go:331), a fold removes the folded note's slug, and a darn task has no run until released, so the default-batched triage outcomes never reach the orch."
    fix: "In D1 (decision-record.md:61), add: an event the dobby's own triage agent records is scoped to that dobby's worktree, whatever its slug; an event whose slug the board no longer holds is scoped by the worktree that recorded it. In D9 (decision-record.md:206), name what each outcome event carries: the note's slug and, for a darn task, the task's slug. Add a triage fold outcome to the D1 acceptance test's events."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:123
    summary: "D4 says the driver continues the round after the grant, but the driver has no action that records a circling decision, the escalation stays cause hard-cap which D3 does not rule, and a decision-class BLOCKING finding at the cap reaches the fixer only through --in-scope, so the granted round can be spent without the finding ever reaching the fixer."
    fix: "In D4 (decision-record.md:123-127), name the actor and verb after the grant: the arbiter, at a cause-hard-cap escalation whose segment holds a grant, runs lym loom circling continue below the raised cap, and for a decision-class open finding it rules as D3 does (with --in-scope <id> when the ruling leaves fixer work). Name how the arbiter reads the cause. Add to the D4/D5 acceptance test a row with a decision-class BLOCKING finding at the cap that reaches the fixer in the granted round."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:175
    summary: "D8 counts wakes against batched lines per class from the hub events' class field, but the class says which class an event is, not whether it woke the orch or was batched, and the flush event records only its line count."
    fix: "In D8 (decision-record.md:175-177), have the flush's hub event name the ids it reported (or its count per class), and count an event of the span as batched when a flush event names it and as a wake otherwise; or record a delivery mark beside class on each event. Update the D8 acceptance bullet to count a span where one landing woke the orch at halts and one was batched at full."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:204
    summary: "D9's new board guard leaves its bound partly unstated: nothing in the dobby's batch filters out Decision-for notes, so only the stencil keeps the agent from making a task of one; the guard does not say what a darn task it makes may carry (recipe, run_settings such as beam.autonomy, depends_on, front, priority); and the agent escapes the run-agent task refusal only if its strand name carries no slug, which D9 does not state."
    fix: "In D9 (decision-record.md:204-205), state the guard's bound in full: the dobby leaves every note titled 'Decision for' out of the agent's batch; the guard admits a new task only with recipe darn, made from notes of its batch, with no run_settings, project, lane, order, front or priority; and the agent's strand name carries no slug, as the intake agent's does (internal/intakeagent/agent.go:28; internal/boardengine/taskguard.go:15-17). Extend the D9 board acceptance bullet to refuse a darn task carrying run_settings."
  - id: F9
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:99
    summary: "D3 closes the segment even when a ruling needs an action no run agent can take, such as a measurement from the prime, so a run can land on a ruling whose premise was never checked; D3 states no bound on what that path lets through beyond the orch reading the note afterwards."
    fix: "In D3 (decision-record.md:99-100), split the case: a ruling whose correctness rests on the outside action (a measurement or a hub-wide key the change needs to be right) hands on as today, and is added to the 'It still hands on when' list at decision-record.md:109-113; only an outside action that is a follow-up independent of the ruling is named in the note while the segment closes."
  - id: F10
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:247
    summary: "Both Open risks questions need the run's parent: D9's triage agent and the Goal's frame rest on creel #5823 and #5825, which no added decision or Decision-for note records, and D5 and D6 depart from the entry's rules 3 and 4; no added entry or Decision-for note answers either."
    fix: "For the run's parent: (1) rule whether building the triage agent (D9 beyond its seating table) is in this task's scope or is filed as a note; (2) rule whether D6's drop of entry rule 3 and D5's re-run on transient halt kinds in place of entry rule 4 stand. Recording both creel mails and the two rulings with lym loom decision add lets later rows read them; the writer then drops the two Open risks lines at decision-record.md:247-251."
  - id: F11
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:126
    summary: "D4 does not say whether the grant applies to the Harden-Bouncer segment, whose hard cap is read on its own path (loomcli/hardenwiring.go hardenHardCap, hardener.hard_max_bounces), so its list of cap readers may miss one or the segment set is unstated."
    fix: "In D4 (decision-record.md:126-127), name the segments the grant covers: either every review segment, with Harden-Bouncer's cap reader in the list of readers that read the grant, or every review segment but Harden-Bouncer, which stays as today."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:191
    summary: "D9's seating table gives release order to the orch, while the triage agent makes and releases darn tasks itself."
    fix: "In D9's table row at decision-record.md:191, change 'release order' to 'release order among tasks other than the triage agent's own darn tasks', or say in D9 at :198 that the agent releases each darn task it makes and the orch keeps the order of every other release."
  - id: F13
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:264
    summary: "Several acceptance criteria that add a test name no tier: D1's configengine refusal, D2's table rows, D3's arbiter test, D8's convergence and digest tests and both D9 tests; D1's dobby test names its tier only as 'the lowest tier the dobby's creel seam allows'."
    fix: "In ## Acceptance criteria (decision-record.md:259-279), append a tier to each test bullet, in the repository's tiergate numbering (0 or 1): 'Tier 0' for the configengine, stopclass, arbiter, report and board tests over in-memory fixtures, and the tier the dobby's existing triage tests use for the D1 and D9 dobby tests. Unverified: which tier the dobby's triage tests require; the fixer reads internal/dobbyengine's triage test's tiergate.Require call."
---

### [MEDIUM] D5 rests on a landing-halt kind that does not exist yet

**Location:** `_lym/discussion/decision-record.md:137`
**Issue:** `landingshed` sorts landing halts by reason prefix (`internal/landingshed/handback.go:13-18` reads `LandingStopPrefix`; `finalize_land.go:15` and `finalize_owner.go:19` hold the other prefixes), and the budget-only, memory-pressure, runner-crash and config-refusal halts share one prefix (`internal/landingshed/doc.go:145-151`).
D5 says `landingshed` "records" a typed kind and the Auto-mode line says the transient set comes from "the halt kinds `landingshed` lists", both written as if existing.
The driver builds its stop's hand-back from the reason text (`internal/sheddriver/driverules.go:158`), so D5 also needs the kind persisted where a restarted driver reads it; its once-per-visit bound depends on that.
Raised by bound-breaker, existing-paths, walkthrough and the handler.

### [MEDIUM] D5's budget-only re-run overrides a documented landingshed rule unaddressed

**Location:** `_lym/discussion/decision-record.md:138`
**Issue:** `internal/landingshed/doc.go:150-151`: a budget-only gate "halts the same way, with no rerun: cutting tests to a time is the writer's design call, which the run's parent settles by sending the run back."
D5 makes exactly that halt transient on one archived case and does not say the rule changes or what keeps an over-budget package from landing.
Raised by existing-paths, bound-breaker and the handler.

### [MEDIUM] D1 can lose a batched event with no trace

**Location:** `_lym/discussion/decision-record.md:56`
**Issue:** Today `settleLandNotices` (`internal/dobbyengine/landnotice.go:163-184`) keeps an owed notice until it posts and records `KindLanding` only then.
D1 clears the owed line at once, names no writer for the batched landing's event, and a failed append is dropped by contract (`internal/hubevents/doc.go`, Appends).
D1 also leaves open whether the mark advances when the flush's own post fails.
Raised by existing-paths, interactions, walkthrough and bound-breaker.

### [MEDIUM] D1's late-commit window has no stated basis

**Location:** `_lym/discussion/decision-record.md:63`
**Issue:** Lines are stamped under the board lock and committed at once on their machine; a line arrives late only by another machine's push and replay (`internal/hubevents/doc.go`), and nothing bounds that lag to one `beam.report_batch_min`.
The rubric's unpinned-tool-fact rule applies: the window rests on how the record's lines arrive, with no pin.
Raised by bound-breaker and the handler.

### [MEDIUM] D1's flush scope drops D9's triage outcomes

**Location:** `_lym/discussion/decision-record.md:61`
**Issue:** The flush keeps events whose slug resolves to a run of the dobby's beam; triage events carry an empty slug today (`internal/dobbyengine/triage.go:331`), a fold removes the note's slug, and `lym-settle` is batched by default, so triage outcomes vanish from the orch's view, against D1's bound and D9's Open risk.
Raised by interactions, bound-breaker and walkthrough.

### [MEDIUM] D4 names no actor for the granted round

**Location:** `_lym/discussion/decision-record.md:123`
**Issue:** With the grant, `AwaitsOperator` goes false and `decideDrive` sends the stop to the arbiter (`internal/sheddriver/driverules.go:300-303`); the driver records no circling decision itself, and D3 rules only cause `decision`.
A decision-class BLOCKING finding at the cap reaches the fixer only through `--in-scope` (`internal/shedadapters/circling.go:40-43`), so the granted round can pass without it.
Raised by walkthrough and interactions.

### [MEDIUM] D8's digest cannot tell a wake from a batched line

**Location:** `_lym/discussion/decision-record.md:175`
**Issue:** The `class` field records an event's class, not its delivery, and the same class wakes at `halts` and is batched at `full`; the flush event records only a line count.
Raised by walkthrough.

### [MEDIUM] D9's guard bound is partly unstated

**Location:** `_lym/discussion/decision-record.md:204`
**Issue:** The dobby's triage batch has no `Decision for` filter (no match in `internal/dobbyengine/triage.go`), so the skip rests on the stencil alone.
The intake guard states every field a new entry may carry (`internal/boardengine/intakeguard.go:125-129`); D9's guard names none for a darn task, so a task with `run_settings` setting `beam.autonomy` passes as written.
`IsRunAgentSession` refuses task creation for any slugged non-orch name (`internal/boardengine/taskguard.go:15-17`), so the agent's slug-free name is load-bearing and unstated.
Focus item 1: this is no rubric finding about the run filing a task; D9 builds a lym agent that makes darn tasks, and the run itself files none.
Raised by bound-breaker and the handler.

### [MEDIUM] D3 closes a segment on a ruling whose premise awaits an outside action

**Location:** `_lym/discussion/decision-record.md:99`
**Issue:** "A ruling that needs an action no run agent can take, such as ... a measurement from the prime, names that action in the same note, and the segment still closes."
When the ruling's correctness depends on that measurement, the run lands before anyone takes it, and D3's bound is only the orch reading the note afterwards.

### [MEDIUM] Open risks: two questions for the run's parent

**Location:** `_lym/discussion/decision-record.md:247`
**Issue:** The record holds no `Added after Discussion` section, and the board shows no `Decision for full-autonomy-real-rules` note, so neither question is answered.
The triage agent's scope rests on creel #5823 and #5825 alone (support-log Turns 1 and 3), and D5 and D6 depart from entry rules 3 and 4.
Per the discussion stencil's Step 4 these go to the parent through this perch.

### [LOW] D4 leaves the Harden-Bouncer segment unstated

**Location:** `_lym/discussion/decision-record.md:126`
**Issue:** `hardenHardCap` (`internal/loomcli/hardenwiring.go:418-420`) reads Harden-Bouncer's cap from `hardener.hard_max_bounces` on its own path; D4's list of cap readers does not say whether it reads the grant.
Raised by bound-breaker.

### [LOW] D9's seating table and its triage agent disagree on release

**Location:** `_lym/discussion/decision-record.md:191`
**Issue:** The table gives "release order" to the orch, and D9's text has the triage agent release the darn tasks it makes.

### [LOW] Acceptance criteria name no tier for several tests

**Location:** `_lym/discussion/decision-record.md:264`
**Issue:** The discussion spec asks each added test's intent and tier; the D1 configengine, D2, D3, D8 and both D9 test bullets give none, and D1's dobby test gives no tier number.
Every D id appears in a bullet, and the D4/D5 broad test is the one test per case pattern the rubric wants, so the rest of the criteria hold.

## Rejected

- Relocation (focus item 6): no Decision text is deliberation narrative; each Rationale line states the evidence its Decision rests on and stays.
- D3's entry-goal bound held by stencil and review alone: the Constraint at `decision-record.md:235-236` states the bound, which meets the rubric's attack-surface question; no finding beyond F9.
- D1 class field: D1 states it as new ("a new `class` field"), and the existing `Kind` key (`internal/hubevents/event.go:93-116`) does not carry class or delivery, so the new-versus-existing question of focus item 3 is settled for it.
