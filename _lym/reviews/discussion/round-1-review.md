---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:127
    summary: "D5 step 4 re-captures the drift baseline through driftengine's main capture at Dependency-Await, but CheckMainCapture refuses a main capture at any row other than Drift-Baseline or a blocked Drift-Await, and whenever HEAD is not the pair's merge base; D3's Drift-Baseline after Ahead-Await's merge meets the same HEAD check, and the record neither changes the precondition nor pins whether the merge fast-forwards"
    fix: "In D5 step 4, state the change the re-capture needs and pin it: CheckMainCapture (internal/driftengine/checkmain.go) admits a main capture at a DependencyAwait row, and compares HEAD with the merged tip the merge record names instead of pairMergeBase (internal/loomcli/driftwiring.go) once a plan-ahead record is marked merged or being merged. Do the same for D3's path into Drift-Baseline, or record as a pinned fact, with the test or command output it rests on, that the merge of the parent into B's commit-free code branch fast-forwards, so that HEAD equals the merge base. Unverified: whether Parent-Align's merge fast-forwards; no merge argument was found in internal/fabricengine or internal/landingshed. Add a Constraint fact citing internal/driftengine/checkmain.go for the precondition, and a D5 criterion that the re-capture at Dependency-Await passes and that Drift-Await then finds the capture's head equal to HEAD."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:157
    summary: "D6 states no runfsm.Act answer for Parked and no place for it in the state order beyond 'above running', so a new state falls to AnswerAct; hand verbs (lym batten run, lym loom resume, goto) then act on a parked run and reopen its session, while the dobby's own resume cannot reach D5 step 3, since the mark that only step 3 clears keeps the run judged Parked and skipped by pass planning"
    fix: "In D6's park-mark bullets, state: the place of Parked in runfsm's order (below Landed, Cancelled, Cancelling and Paused, above Halted, Landing and Running, or the order the writer picks, with the reason); Act's answer for Parked (a wait with a new Reason and a refusal naming its way forward, the dobby's resume or a goto), and which verbs set it aside through runfsm.Aside; and how the dobby's resume reaches the row: either the resume pass sets Parked aside, or the dobby clears the park mark in a committed transition before it reopens the session, so the run reads Running when its pass starts. Add a Tier0 criterion in internal/runfsm for the order and the act answer, and a criterion that a hand lym batten run on a parked run with a pending dependency is refused with its way forward."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:181
    summary: "D6's bound says the parent can move a parked run by goto or cancel, but only D5 step 3 clears the park mark and only once nothing is pending; a goto from Dependency-Await or Ahead-Await to Plan-Write or Ahead-Check leaves the committed mark, so the run is judged Parked at its new row and never driven; D2's goto back to Ahead-Check with every dependency landed writes no record and never says it removes the old record, whose unmerged state keeps D4's exemption on and sends D5 through its merge again"
    fix: "In D6, add a bullet naming every path that clears the park mark: a goto out of a DependencyAwait row, a cancel and a discard (with D9's ahead_of clear), and Ahead-Check's own entry, which removes the old plan-ahead record whole before it writes a new one or none. In D2's Bound, replace 'A goto back to Ahead-Check takes a fresh snapshot and a fresh verdict and rewrites the mark' with that removal, and state that a goto to Ahead-Check after Webster has committed code is refused or not offered, since D5 step 4 rests on B holding no code change. Add D2 and D6 criteria: a goto from a parked Dependency-Await to Plan-Write leaves the run judged Running with no park mark, and Ahead-Check after a goto with every dependency landed leaves no plan-ahead record."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:133
    summary: "D5 marks the record merged only at step 7, after D7 has recorded its entries, so a re-entry after a crash or halt between steps 3 and 7 merges, re-captures the baseline, gates, spawns the fixer and records every proposed entry again through lym loom decision add, which appends with no dedup"
    fix: "In D5, add progress marks to the plan-ahead record, each committed with the step it follows: the merged tip after step 3 and 'realigned' with the recorded entry titles in the same commit as D7's decision add. On re-entry the row skips each step whose mark is set: no second merge when the merged tip is recorded, no fixer and no recording when 'realigned' is set. State that step 4's capture is re-run only when no passed capture on the merged tip exists. Add a D5 Tier1 criterion: a Dependency-Await re-entered after D7 recorded its entries records none again and goes on to step 7."
  - id: F5
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:205
    summary: "Neither way forward of D7's over-cap Stuck lets the row pass: after recording the calls by hand, the resume re-enters D5 at step 3, re-runs the fixer and is Stuck over the same cap again; a goto to Plan-Write runs with D4's exemption still on, since step 7 never marked the record merged; this breaks PATTERN-refusal-way-forward's rule that a refusal names a way forward that works"
    fix: "In D7, state that the over-cap Stuck first records the fixer's report as 'realigned' with no entries (F4's mark) and marks the plan-ahead record merged with the aligned tip set (D5 step 7), so a resume after hand-recorded entries goes straight to step 8's routing, and a goto to Plan-Write plans with the exemption off. Name that way forward in the Stuck's text: record the calls with lym loom decision add --amends-plan, then lym loom resume, or lym loom goto --to Plan-Write. Extend the D7 criterion so that after a hand-recorded amending entry the resumed row routes to Plan-Burler-Review without spawning a fixer."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:64
    summary: "D2's 'the driver re-calls it as it re-calls any yielding row' is false: a yield ends the driver with ExitYield (internal/sheddriver/drive.go:335-337), and only the dobby's next pass re-calls the row; nothing bounds the yield, so an A that reached Webster by goto past Plan-Bouncer, or whose records push is refused for good, keeps B yielding on every pass with its slot and session held"
    fix: "In D2's yield bullet, replace the sentence with the pinned fact: a yield ends the pass with ExitYield (internal/sheddriver/drive.go, internal/sheddriver/doc.go), and the dobby's next pass re-calls the row. Bound the wait: past a stated limit, a new loom row setting such as tapestry.plan_ahead.snapshot_wait_min with its default, measured from the first yield recorded in the plan-ahead record, the row gives the verdict wait with the reason 'snapshot plan not approved' and parks at Ahead-Await. Add the setting to Constraints' config bullet and a D2 criterion for the bound."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:154
    summary: "D6 writes and commits the park mark before every yield of a DependencyAwait row, but a yield ends the pass and each later pass re-calls the row, so the mark is committed again on every pass; the order between the committed mark and the dobby ending the driver, session and window, and what a crash between them leaves, are unstated"
    fix: "In D6's park-mark bullets, state that the row writes and commits the mark only when absent, and that the dobby ends the run's processes, reed session and Konsole window only after it reads the committed mark through runfsm.Judge, so a crash before the commit leaves a running run the dobby drives again and a crash after it leaves a parked run whose session the dobby closes on its next pass. Add these orders to the D6 Tier2 criterion."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:136
    summary: "D5 step 8 'routes the run to the recipe's amendment_target' names no mechanism: a producer returns Done, Stuck, Yield or Reroute, and the only edge a row's own call routes by is on_reroute, which spends Shed's reroute cap; the record names neither the edge nor its bound"
    fix: "In D5 step 8's first branch, state that Dependency-Await declares on_reroute: Plan-Burler-Review in jacquard-recipe.yaml and returns Reroute, that Shed's reroute cap bounds the edge as it bounds Webster's, and whether the two rows share one reroute budget. Add a Bound line naming what the edge can skip (Plan-Write) and what bounds it."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:204
    summary: "D7 has Go record entries through lym loom decision add's writer, whose --by labels are only parent, operator and arbiter and whose caller check admits only those callers (internal/loomcli/decision.go:68-70, 804-846); the record names no label, so a fixer's proposal would be recorded as the parent's or the operator's"
    fix: "In D7, name the label Go records under, a new constant beside decisionByArbiter in internal/loomcli/decision.go such as ahead-align, admitted only to the in-process call from the Dependency-Await row, and state that the Added after Discussion heading then reads (ahead-align, <date>). Extend the D7 criterion to assert the label on a recorded entry."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:203
    summary: "An entry that names no card counts as one card under D7's cap and gets no amends-plan flag, so with a clean gate the row is Done and the plan never carries it; 'every gate finding is covered by some entry' is the fixer's claim, which Go checks nowhere"
    fix: "In D7, state that Go refuses a report in which a gate finding's card is named by no entry, and treats it as a fixer failure with its Stuck and way forward. State that an entry naming no card also routes through amendment_target, since Plan-Review then checks some card carries it. Add both to the D7 criterion."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:156
    summary: "D6 says pairteardown.ReadRun reads the park mark, but with no pair on this machine ReadRun reads the child record from origin through fabricengine.OriginRunStatus, which returns only the status record's bytes; the park mark in _lym/loom/plan-ahead.yaml is never read there, so other machines and views read a parked run as Running"
    fix: "In D6, state how ReadRun reads the park mark with no pair here: a new fabric read of the plan-ahead record at the run's records-branch remote-tracking tip, beside OriginRunStatus in internal/fabricengine/originreads.go, or carry the park mark in the child's status record, which OriginRunStatus already reads. Add a TestReadRun row for a parked run whose pair stands elsewhere."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:228
    summary: "D9's 'every board writer carries the field through a rewrite' does not hold for the Bolt replay, which merges only the fields replayFields lists and keeps origin's value for any other key (internal/boardengine/replay.go:190-215), so a replayed ahead_of set or clear is lost and D8's chain bound reads a stale mark; Ahead-Check's set also cannot ride SetRunStatus, which writes nothing when the status is unchanged"
    fix: "In D9, state that ahead_of joins replayFields in internal/boardengine/replay.go, and that Ahead-Check and the clear steps write the field through a board setter of its own, committed and pushed like a status transition, not through SetRunStatus. Add a D9 criterion that a replayed local ahead_of set survives a replay onto a moved origin."
  - id: F13
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:92
    summary: "D3's bound says the merge record names the merged tip so later rows read it, but D3 reuses only D5's merge step and only D5 step 7 sets the aligned tip; with no aligned tip, Parent-Align reads the parent's changes from the fork point (internal/landingshed/fixer.go:55-56), so it re-reads A's whole landing as brought in"
    fix: "In D3's third bullet, state that Ahead-Await sets the merge record's aligned tip to the merged tip when it marks the record merged, as D5 step 7 does, and extend the D3 criterion to assert the aligned tip."
  - id: F14
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:124
    summary: "D5 step 3 reuses Parent-Align's merge code, but ParentAlign.Call couples the merge with the landing gate and the parent-align code fixer, and keys its attempts on parentAlignName; the record does not say whether Dependency-Await runs that gate and code fixer before D7's ahead-align fixer, or only the merge, nor how its attempts are keyed apart"
    fix: "In D5 step 3, state which parts of ParentAlign.Call Dependency-Await runs: the merge alone, or the merge with the landing gate and the parent-align fixer on a conflict, and state that the attempts record takes the producer name the row passes rather than the parentAlignName constant (internal/landingshed/parentalign.go). Name the Stuck a merge conflict the fixer cannot settle gives, with its way forward."
  - id: F15
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:71
    summary: "The plan-ahead record is YAML (plan-ahead.yaml), but internal/state keeps unknown keys only for JSON (WriteJSON, UpdateJSON); WriteFile writes raw bytes, so 'tolerant of unknown keys and rewritten through internal/state' and the D2 round-trip criterion cannot hold as written, and PATTERN-tolerant-records binds Go-written JSON records"
    fix: "In D2's record bullet and in Constraints' PATTERN-tolerant-records bullet, make the record JSON at _lym/loom/plan-ahead.json, read and rewritten through state.ReadJSON and state.UpdateJSON, and update every other mention of plan-ahead.yaml in D2, D6 and the criteria. The other choice is to keep YAML and state how unknown keys survive a rewrite, as internal/landingshed/mergerecord.go does for its own YAML record."
  - id: F16
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:257
    summary: "Constraints list 'an unreadable snapshot' as a new Stuck, but D2 introduces no such Stuck, and the list omits Stucks the new rows can give: a merge conflict at Dependency-Await or Ahead-Await, a failed re-capture, and the fixer failing; none has a criterion reaching it, as PATTERN-refusal-way-forward requires"
    fix: "In D2, add the unreadable-snapshot Stuck: when the dependency's records branch tip cannot be read, locally or at origin, the row is Stuck naming the way forward (lym fabric pull in the prime, then lym loom resume). In Constraints' PATTERN-refusal-way-forward bullet, list every new Stuck: the re-align cap, the unreadable snapshot, gate findings with no amending entry, the merge conflict the fixer cannot settle, the failed re-capture and a fixer report that fails Go's check (F10). Add one table-driven Tier1 criterion reaching each."
  - id: F17
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:281
    summary: "Acceptance criteria leave checks for the reviewer to infer: no Review bullet for the check session's stencil (what it reads, its verdict file and the reasons per dependency); no criterion for D6's hub start, beam start and hibernate-wake paths leaving a parked run closed; no criterion for ahead_of surviving board writers or being cleared on landing; no criterion for D1's dobby view of a plan-ahead start"
    fix: "Add under Acceptance criteria: a D2 Review bullet naming the check session's stencil (its name under contracts/stencils/loom/) and the statements it must make: it reads B's record and every snapshot, writes ahead or wait with a reason per dependency, and edits nothing else; a D6 Tier1 criterion that the hub start, beam start and hibernate-wake reopen paths leave a parked run's session closed; a D9 criterion that a landing clears ahead_of and that a board rewrite by another writer keeps it; a D1 criterion for what the dobby view shows a released B that the plan-ahead check will start."
  - id: F18
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:204
    summary: "D7's tapestry.plan_ahead.realign_cap and D2's tapestry.plan_ahead.check_model have no default stated, so the bound D7 rests on has no value and the check session's model is open"
    fix: "In D7, state realign_cap's default card count and its refusal below 1; in D2, state check_model's default model-spec, or that it falls back to a named existing key such as tapestry.plan.reviewer_model. Add both defaults to Constraints' PATTERN-config-layers bullet and a criterion that the defaults load."
  - id: F19
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:238
    summary: "D10's glossary line gives 'parked run' a new meaning while lym already says a driver has 'parked' when it waits halted for the resume line (lym loom resume and start, StartNotParkedKind, driver_not_parked in internal/loomcli/resume.go); a halted run's driver is then parked while its run is not a parked run"
    fix: "In D10, either pick a term the code does not already use for the dependency wait, such as 'shelved run', and use it throughout D3, D6, D9 (the board text 'parked ahead of') and the criteria, or keep 'parked run' and extend the glossary line's Never list and its definition to tell it apart from a driver parked at a halt, naming both senses."
  - id: F20
    severity: MEDIUM
    class: scope
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:172
    summary: "D6's resume keys on the dependencies the plan-ahead record holds, so a dependency added to B's depends_on after Ahead-Check is never waited on and B builds before it lands, against Scope's 'B builds only after each dependency has landed'"
    fix: "In D6's resume bullet and D5 step 2, key the wait on boardengine.Dependencies.Pending over B's current depends_on, not on the recorded list, and state that a dependency absent from the record gets no snapshot and is met only by landing. Add the case to the D6 Tier0 criterion."
  - id: F21
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:275
    summary: "The board entry's Bounds end with a bare 'Not for now (operator, 2026-11-28)', and no Decision for pipelined-chain-planning note or added entry settles it; the record reads it as the reason the entry runs motif, but it may cut a bound or part, and if it means the whole plan-ahead is not for now the task's purpose is in doubt"
    fix: "For the parent: confirm the record's reading (the bullet marks the entry as motif-only and cuts nothing), or name what the bullet cuts. Once answered, the writer drops the Open risks line and changes any Decision the answer cuts."
  - id: F22
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:176
    summary: "D6's 'The row then finds no dependency pending and goes on at D5's step 3' is wrong for a run parked at Ahead-Await, which goes on at D3's merge with no re-capture, gate or fixer"
    fix: "In D6's resume bullet, write that the row goes on at D3's merge for Ahead-Await and at D5's step 3 for Dependency-Await."
  - id: F23
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:99
    summary: "On D3's wait path B plans after A has landed, but D4 still gives Plan-Write the snapshot directories as inputs, though they are A's pre-landing record and plan, stale against the merged code"
    fix: "In D4's first bullet, state that the snapshot directories are inputs only while the plan-ahead record exists and is not marked merged, so a Plan-Write after D3's merge reads none."
  - id: F24
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:45
    summary: "D1's 'The dobby view's waiting list shows an entry with a run status as running' describes nothing reachable, since BuildView lists only released entries with an empty status; the reachable gap is the other way: before its start a B the plan-ahead check will start is shown held by its dependencies, and heldStart's refusal branch, which requires no pending dependencies, never posts a plan-ahead B's start refusal"
    fix: "Replace D1's waiting-list sentence with: the dobby view's waiting list and heldStart's refusal branch (internal/dobbyengine/view.go, internal/dobbyengine/starts.go) read the plan-ahead start condition beside Pending, so a B the plan-ahead check admits is shown ready and its start refusal is posted."
  - id: F25
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:182
    summary: "D6's bound, 'the number of parked runs is bounded only by the dependents released, since each one took a run place', bounds nothing: the place is given back at park, so the dobby starts more tasks and parked pairs pile up past beam.max_runs, each with its pair and baseline on disk"
    fix: "In D6's Bound, state plainly that parked runs are unbounded in number and why that is accepted (disk only, no process), or bound them: no new plan-ahead start while the parked runs of this dobby reach beam.max_runs."
  - id: F26
    severity: NIT
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:260
    summary: "The Constraint fact says the run view's NoSlot, OwnedElsewhere and EntryEnded are the slot exemptions, but slotsTaken reads the owned-elsewhere exemption from the dobby state record (record.Runs[slug].OwnedElsewhere), not from the run view"
    fix: "In the Constraint citing internal/dobbyengine/passes.go, cite internal/dobbyengine/starts.go's slotsTaken and write: the run view's NoSlot and EntryEnded and the dobby state record's OwnedElsewhere are the exemptions."
---

The record carries the operator's design: a release derived from board status, an up-front verdict, a snapshot exemption, one wait engine, a parked state, and a fixer that proposes entries under a cap.
The weak points are the new row's re-entry and exit paths, the new `Parked` state's place in the act rule, and the drift capture the merge needs, which today's code refuses.

### [BLOCKING] Drift re-capture at Dependency-Await is refused by today's precondition

**Location:** `_lym/discussion/decision-record.md:127` (D5 step 4), and D3's path into Drift-Baseline.

**Issue:** `CheckMainCapture` (`internal/driftengine/checkmain.go:24-39`) admits a main capture only at Drift-Baseline or a blocked Drift-Await, and only when HEAD equals the branch point, which `internal/loomcli/driftwiring.go:137` takes as `pairMergeBase`.
D5 step 4 runs at Dependency-Await, so the capture is refused there.
Without a fresh capture, Drift-Await is Stuck on `capture.Head != head` (`internal/driftengine/await.go`).
D3's Drift-Baseline after a merge passes only if the merge fast-forwards B's empty code branch, and no lens and no read of mine found the merge arguments to tell.
Three lenses and my own read reached this.

### [BLOCKING] Parked has no act answer and no place in the order, and the resume cannot reach the row

**Location:** `_lym/discussion/decision-record.md:157` (D6).

**Issue:** `runfsm.Act` (`internal/runfsm/act.go:112-140`) answers act for any state it does not list.
D6 places `Parked` only above Running in `order` (`internal/runfsm/state.go:67-103`).
So a hand `lym batten run`, `lym loom resume` or goto acts on a parked run while its dependency is pending.
The dobby's own resume meets a run still judged `Parked`, since only D5 step 3 clears the mark and the row runs only once a pass drives it, which `planPass` refuses to a skipped run.
Its place against Cancelling and Paused decides whether a cancel or a pause of a parked run reads at all.

### [BLOCKING] A goto out of a parked row leaves the park mark, and Ahead-Check never removes an old record

**Location:** `_lym/discussion/decision-record.md:181` (D6 Bound), with D2's Bound at line 74.

**Issue:** D6 offers a goto or a cancel as the parent's way to move a parked run, but no path except D5 step 3 clears the mark.
The run at its new row is judged `Parked`, skipped by passes and stranded until the dependency lands.
D2's goto back to Ahead-Check writes no record when every dependency has landed, and leaves the old one in place, unmerged, with D4's exemption on.
A goto there after Webster committed code also breaks D5 step 4's premise that B holds no code change.

### [BLOCKING] Dependency-Await's re-entry repeats the merge, the capture, the fixer and the recorded entries

**Location:** `_lym/discussion/decision-record.md:133` (D5 step 7).

**Issue:** The merged mark is written last, after D7 recorded its entries.
A re-entry after a crash or halt between steps 3 and 7 finds nothing pending and an unmerged record, so it runs every step again.
`lym loom decision add` appends with no dedup, so the entries and the amendment record's lines are recorded twice.

### [BLOCKING] The over-cap Stuck names ways forward that never let the row pass

**Location:** `_lym/discussion/decision-record.md:205` (D7).

**Issue:** After the parent records the calls by hand, the resume re-enters at step 3, the fixer proposes the same entries and the row is Stuck over the cap again.
A goto to Plan-Write plans with D4's exemption still on, because step 7 never ran.
PATTERN-refusal-way-forward needs a way forward the receiving agent can perform.

### [MEDIUM] D2's yield rests on a false premise and has no bound

**Location:** `_lym/discussion/decision-record.md:64` (D2).

**Issue:** A yield ends the pass with `ExitYield` (`internal/sheddriver/drive.go:335-337`); the dobby's next pass re-calls the row.
A dependency moved to Webster by goto past Plan-Bouncer, or a records push refused for good, keeps B yielding on every pass with its slot and session held, and nothing ends that.

### [MEDIUM] The park mark is committed on every pass, and its order against the dobby's process end is unstated

**Location:** `_lym/discussion/decision-record.md:154` (D6).

**Issue:** Each pass re-calls the parked row, which writes and commits the mark again before it yields.
Who ends the driver, session and window relative to the committed mark, and what a crash between them leaves, is not stated.

### [MEDIUM] D5 step 8's route names no edge and no bound

**Location:** `_lym/discussion/decision-record.md:136` (D5 step 8).

**Issue:** No producer outcome routes to a named row; Webster reaches Plan-Burler-Review through `on_reroute` and Shed's reroute cap (`contracts/recipes/jacquard-recipe.yaml:45-48`).
The record names neither the edge nor its cap, so the rubric's attack-surface bullet applies.

### [MEDIUM] Go-recorded entries have no `--by` label

**Location:** `_lym/discussion/decision-record.md:204` (D7).

**Issue:** `internal/loomcli/decision.go` admits only `parent`, `operator` and `arbiter`, and its caller check admits only those callers.
A proposal Go records from the run's own row would carry the parent's or the operator's name.

### [MEDIUM] A card-less entry bypasses the ring, and the coverage claim is unchecked

**Location:** `_lym/discussion/decision-record.md:203` (D7).

**Issue:** A card-less entry counts as one card, carries no amends-plan flag and triggers no route.
With a clean gate the row is Done and no card carries the entry.
Go never checks that the fixer covered every gate finding.

### [MEDIUM] ReadRun cannot read the park mark without the pair

**Location:** `_lym/discussion/decision-record.md:156` (D6).

**Issue:** `ReadRun` reads the child record through `OriginRunStatus` when the pair stands elsewhere (`internal/pairteardown/runread.go:229-237`).
That reads only the status record, so other machines read a parked run as Running.

### [MEDIUM] ahead_of is lost by the Bolt replay and cannot ride SetRunStatus

**Location:** `_lym/discussion/decision-record.md:228` (D9).

**Issue:** `replayFields` (`internal/boardengine/replay.go:190-215`) merges only the fields it lists and keeps origin's value for any other key.
`SetRunStatus` writes nothing when the status is unchanged, which is the case when Ahead-Check sets the field.

### [MEDIUM] D3's wait path leaves the aligned tip unset

**Location:** `_lym/discussion/decision-record.md:92` (D3 Bound).

**Issue:** Only D5 step 7 sets the aligned tip.
With none, Parent-Align reads from the fork point (`internal/landingshed/fixer.go:55-56`) and treats A's landing as brought in again.

### [MEDIUM] D5 step 3's reuse of Parent-Align's merge is ambiguous

**Location:** `_lym/discussion/decision-record.md:124` (D5 step 3).

**Issue:** `ParentAlign.Call` runs the landing gate and the parent-align fixer with the merge and keys its attempts on `parentAlignName`.
The record does not say which of these Dependency-Await runs, or how its attempts stay apart.

### [MEDIUM] The plan-ahead record cannot keep unknown keys as YAML through internal/state

**Location:** `_lym/discussion/decision-record.md:71` (D2).

**Issue:** `internal/state` offers `WriteJSON`, `UpdateJSON` and `ReadJSON`, with key keeping for JSON only, and `WriteFile` for raw bytes.
The record's claim and the D2 round-trip criterion cannot hold for a YAML file rewritten there.

### [MEDIUM] The Stuck list in Constraints and the Decisions disagree

**Location:** `_lym/discussion/decision-record.md:257` (Constraints).

**Issue:** D2 never defines the unreadable-snapshot Stuck the Constraint names.
The merge-conflict, re-capture and fixer Stucks of the new rows are missing from the list.
No criterion reaches any of them.

### [MEDIUM] Acceptance criteria leave checks to infer

**Location:** `_lym/discussion/decision-record.md:281` (Acceptance criteria).

**Issue:** The check session's stencil has no `Review:` bullet.
D6's closed-on-start paths and D9's landing clear and writer survival have no criterion.
D1's view of a plan-ahead start has none either.

### [MEDIUM] The new settings have no defaults

**Location:** `_lym/discussion/decision-record.md:204` (D7), with D2's `check_model` at line 65.

**Issue:** D7's cap is the bound the design rests on, and no value is given for it or for the check session's model.

### [MEDIUM] "parked run" collides with the parked driver

**Location:** `_lym/discussion/decision-record.md:238` (D10).

**Issue:** `internal/loomcli/resume.go` already says a halted run's driver has parked (`driver_not_parked`, `StartNotParkedKind`).
D10's term then gives "parked" two meanings across agents' text.

### [MEDIUM] The resume waits only on the recorded dependencies

**Location:** `_lym/discussion/decision-record.md:172` (D6).

**Issue:** A dependency added to B's `depends_on` after Ahead-Check is never waited on, so B builds before it lands, against Scope.

### [MEDIUM] The bare "Not for now" bullet is the parent's to read

**Location:** `_lym/discussion/decision-record.md:275` (Open risks).

**Issue:** No `Decision for pipelined-chain-planning:` note or added entry settles the bullet.
The record's reading changes no Decision, but another reading could cut a bound or the task.

### [LOW] D6's resume names D5's step for an Ahead-Await run

**Location:** `_lym/discussion/decision-record.md:176`.

**Issue:** An Ahead-Await run goes on at D3's merge, not at D5's step 3.

### [LOW] Stale snapshots stay Plan-Write's input after D3's merge

**Location:** `_lym/discussion/decision-record.md:99` (D4).

**Issue:** D4 gives the snapshots as inputs whether or not the record is marked merged.

### [LOW] D1's waiting-list sentence describes an unreachable view

**Location:** `_lym/discussion/decision-record.md:45` (D1).

**Issue:** `BuildView` lists only released entries (`internal/dobbyengine/view.go:120-123`).
The reachable gap is a released B shown held by its dependencies, and its start refusal never posted.

### [LOW] D6's parked-run bound bounds nothing

**Location:** `_lym/discussion/decision-record.md:182`.

**Issue:** A parked run gives its place back, so the count of parked pairs is not tied to `beam.max_runs`.

### [NIT] The owned-elsewhere slot exemption is the state record's

**Location:** `_lym/discussion/decision-record.md:260`.

**Issue:** `slotsTaken` (`internal/dobbyengine/starts.go:323-329`) reads it from `record.Runs[slug]`.

## Rejected

- D1 admitting a discussed tapestry entry against the entry's "jacquard" scope: not a defect. A discussed tapestry entry runs jacquard's rows from its stored record, and the entry's reason, that a run with its Discussion still to run never plans ahead, holds for it.
- D4's exemption against renames, moves, deletes and shared creates in A's plan: held. B's tree still has the pre-rename paths, so path checks pass. Step 5's gate over the merged tree reports every such ref as fixer input. Plan approval through `SetApproved` re-validates nothing.
- D8 under a fan-in, two dobbys and the start-to-mark interval: held. C needs B past plan approval, and B's mark is set at Ahead-Check, before B's plan exists. A fan-out to two dependents of one A is not a chain.
- Conflicts with running work: none found. `dobby-pause-lift-resume` (at Code-Burler-Review) changes `passes.go`'s lift branch, which D6's skip of Parked sits before. `fabric-core-merge-landing` moves fabric's merge rules into `fabriccore` and leaves landingshed's merge entry point for D5 to reuse. `arbiter-budget-escalations-task` touches the arbiter and Bouncer, not the new rows. The release-order queue (a548f2c18) is the order D6's resume goes ahead of.
- Existing-paths' LOW "decision" rating of the missing `--by` label: kept as F9 at MEDIUM, class `design`, since the writer can name the label.
