## Goal

Dependency-Await re-captures drift, runs the gate and the ahead-align fixer, records within a cap and reroutes to Plan-Review

Takes: ahead-await-merge's DependencyAwait engine, rows, merge record and branch-point rule; plan-ahead-plan-inputs' exemption switch; parked-run-state's runfsm states and goto clear. Of D5 it builds: step 4 apart from the branch-point rule ahead-await-merge built, that is the re-capture through driftengine's main capture when drift.enabled is on, skipped for a recorded scope of off or deferred, CheckMainCapture admitting a running Dependency-Await and one blocked on a capture halt, deferAdmitted admitting lym drift defer at that halt on CaptureHaltPrefix, the detached child or in-process start as Drift-Baseline's, the wait on the capture lock as Drift-Await's, no second capture while one holds the lock or a passed one exists on the merged tip, and the Stuck under CaptureHaltPrefix with the capture's own refusal and way forward; steps 5 to 8 whole, replacing ahead-await-merge's interim Done after step 3; and the second requirement of the round-3 Added after Discussion entry, that step 8's Stuck on gate findings with no amending entry names the goto to Plan-Burler-Review only once an amending entry is recorded, or not at all, beside the decision-add-then-resume and goto-to-Plan-Write ways forward, since settledSegmentGuard (internal/loomcli/settledguard.go) refuses that goto otherwise. It builds every bullet of D7.
Delivers: The ahead-align landingshed fixer mode beside FixerModeParentAlign, one cold session whose attempts record is keyed on Dependency-Await, reading the merge record, the merged range with each recorded dependency's landing commits, every snapshot, B's record and plan and step 5's findings, and writing a re-align report with one parser that refuses no unknown key; Go's check of the report; the card count against tapestry.plan_ahead.realign_cap, default 8, refusing a value below 1 by key name; recording at or under the cap through lym loom decision add's writer with amends-plan on every entry under the label ahead-align, a constant beside decisionByArbiter in internal/loomcli/decision.go admitted only to the in-process call, its heading reading (ahead-align, <date>); the over-cap Stuck naming the report's path; the realigned, merged and settled marks; the reroute through on_reroute; the ahead-align fixer stencil; the tier1 tests the criteria name, the table of every new Stuck of the rows included.
Exports: The finished Dependency-Await row and the ahead-align fixer mode.

## Scope

The part changes these packages:

- internal/loomshed (about 650 changed lines)
- internal/landingshed (about 350 changed lines)
- internal/driftengine (about 60 changed lines)
- internal/loomcli (about 200 changed lines)
- internal/loomengine (about 40 changed lines)
- contracts/stencils (about 60 changed lines)

## Decisions

### D5 — Dependency-Await parks B, merges A's landing and re-aligns

`Dependency-Await` is a new row on the `DependencyAwait` engine.
It sits between Plan-Bouncer's Done and Drift-Await, so Plan-Bouncer's `on_done` becomes `Dependency-Await`.
It is registered in the one `shedrecipe` map.
It declares `on_reroute: Plan-Burler-Review` in `contracts/recipes/jacquard-recipe.yaml`.

Each step below that writes a mark commits it with the step's own change, and a re-entry skips each step whose mark is set.

1. With no plan-ahead record, or one marked settled while no plan amendment record exists, the row clears B's plan-ahead mark when it is still set and is Done.
   A settled record with the plan amendment record present goes to step 8's routing again.
   So a crash after the settled mark and before the reroute still reaches the Plan-Review ring.
2. While a dependency in B's current `depends_on` is pending under `boardengine.Dependencies.Pending`, B parks (D6).
   A dependency absent from the plan-ahead record has no snapshot and is met only by landing.
3. Once none is pending, it clears the park mark and commits that clear on its own, before anything else the step does.
   So a Stuck later in the step leaves a halted run with no park mark, which `lym loom resume` drives.
   It then catches the parent up from origin through fabric, so a landing made on another machine is present.
   It calls `parentMergeTip` with `takeOwedLocal` off, as Parent-Align does (`internal/landingshed/parentalign.go`), so the tip is the parent's upstream tip.
   It refuses to merge when B's HEAD is not an ancestor of that tip.
   The row is then Stuck naming the commits HEAD holds that the tip lacks, with one way forward per kind of commit:
   - for commits on B's code branch that its local parent lacks: move them off B's code branch, keeping them on another branch, then `lym loom resume`;
   - for an owed landing tip, a commit B forked from that the local parent holds and its upstream lacks, with a failed-push record:
     the owed push's way forward as `fabricengine.FailedPushWayForward` words it from that push's own record, then `lym loom resume`;
   - for any other commit the local parent holds and its upstream lacks, such as a hand commit or a diverged parent:
     push those commits of the local parent to its upstream, or move them off it, then `lym loom resume`.
   Otherwise it runs Parent-Align's merge step alone from `internal/landingshed`, the catch-up and the merge-in, with neither the landing gate nor the parent-align fixer.
   B's HEAD is an ancestor of the merged tip, so the merge-in fast-forwards and meets no conflict (Constraints).
   It writes the merge record that Parent-Align and Drift-Verify read, and the merged tip mark.
4. When `drift.enabled` is on, it re-captures the drift baseline on the merged tree through driftengine's main capture.
   A recorded drift scope of off or deferred skips the re-capture.
   `CheckMainCapture` (`internal/driftengine/checkmain.go`) admits a main capture at a running Dependency-Await row, beside Drift-Baseline and a blocked Drift-Await.
   The merge takes the parent's upstream tip and moves no local parent ref (`parentMergeTip` in `internal/landingshed/parentalign.go`).
   So the merge base with the local parent can lag HEAD.
   Every reader of the capture's branch point takes it by one rule:
   the merge record's merged tip when a merge record exists, otherwise the merge base with the local parent.
   The readers are `pairMergeBase` in `internal/loomcli/driftwiring.go`, which serves the row's precheck and the in-process capture,
   and `gitFacts` in `internal/driftcli/wiring.go`, which serves the detached `lym drift capture-child` and a hand `lym drift capture`.
   The merge record is the source because step 3 writes it before this step,
   and it survives Ahead-Check's removal of the plan-ahead record on a goto back.
   `internal/driftcli` reads it through `landingshed.ReadMergeRecord`:
   it has no seam test of its own, and `internal/landingshed`'s import allowlist holds no drift package, so the import makes no cycle.
   The fast-forward leaves HEAD at the merged tip, so the HEAD check passes.
   The row starts the capture as Drift-Baseline does: a detached child that holds the capture lock and is left running, or in this process when a detached start is refused breakaway.
   It waits for the capture to end as Drift-Await does, until the capture lock reads free, and only then reads the capture record.
   The capture moves the old baseline to a backup, and Drift-Await then finds the capture's head equal to HEAD.
   A re-entry that finds a capture holding the lock waits on it and starts no other.
   Otherwise it starts the capture again only when no passed capture on the merged tip exists.
   A refused or failed capture ends the row Stuck with the capture's own refusal and its way forward, under the capture halt prefix `CaptureHaltPrefix`, as Drift-Baseline's capture halt is.
   The ways forward that refusal names work at that halt:
   `CheckMainCapture` admits `lym drift capture` at a Dependency-Await blocked on a capture halt, as it does at Drift-Baseline's,
   and `deferAdmitted` (`internal/driftengine/verbs.go`) admits `lym drift defer` there on the same prefix.
   After either, `lym loom resume` re-enters the row, finds the passed capture on the merged tip or the deferred scope, and goes on to step 5.
5. It runs the plan gate over the merged tree.
   The exemption is off for this run: on the first run because the row sets it aside, and on a resume after step 7 because the record is marked merged.
   The gate's findings are kept as fixer input.
6. It runs the re-align fixer (D7), whose attempts record is keyed on this row's name, so it never spends Parent-Align's.
   D7's recording writes the realigned mark, with the titles of the entries it recorded, in the same commit as those entries.
7. It marks the plan-ahead record merged and sets the merge record's aligned tip to the merged tip.
   A later Parent-Align and Drift-Verify then judge only what landed after it.
8. It then goes one of three ways:
   - When the plan amendment record exists, holding the amending entries D7 or the parent recorded, the row marks the record settled and returns Stuck with `Reroute` set (`internal/shedengine/producer.go`).
     The `on_reroute` edge sends the run to Plan-Burler-Review, the recipe's `amendment_target`.
     The Plan-Review ring carries the amendment and fixes the cards the step 5 findings named, and Plan-Bouncer approves again.
     Its Done enters Dependency-Await, where step 1 clears the mark.
   - When the gate was clean and no plan amendment record exists, the row marks the record settled, clears B's plan-ahead mark and is Done.
   - When the gate had findings and no plan amendment record exists, the row is Stuck for the parent.
     Its way forward is to record the calls with `lym loom decision add --amends-plan`, then `lym loom resume`, or a goto to Plan-Burler-Review or Plan-Write.
     A resume finds the record merged and not settled, so it re-runs step 5's gate and step 8 alone.

Bound: the merge brings in everything else that has landed on the parent, as Parent-Align already does later today.
A chain run in a beam of its own keeps that small.
The `on_reroute` edge skips Plan-Write.
Shed's reroute cap bounds it (`internal/shedengine/reroute.go`), counting each row's reroutes since that row's latest Done, so Dependency-Await's budget is its own and leaves Webster's untouched.
The plan-ahead mark stays set until the re-aligned plan is approved, so no dependent C snapshots B's plan before then (D8).

Rationale: this follows the operator's steps 4 to 6.
It reuses the existing merge, amendment and drift-capture machinery, so the later Parent-Align and Drift-Verify read one consistent history.

### D7 — The re-align fixer proposes, Go records within a cap

The fixer is a new `landingshed` fixer mode, `ahead-align`, beside `landingshed.FixerModeParentAlign`, and it runs as one cold session.

It reads:

- the merge record;
- what the merge brought in, from the parent tip last merged into B to the merged tip, with each recorded dependency's landing commits named;
- each snapshot;
- B's decision record and plan;
- step 5's gate findings.

It writes a re-align report listing the decision entries it proposes.
Each entry names the cards it changes, or none, and the gate findings it covers.
It edits neither the record body nor a card.

Go checks the report before it records anything.
A report its parser refuses, or one in which some gate finding, one that names no card too, is covered by no entry, is a fixer failure.
The row is then Stuck, with the way forward `lym loom resume`, which runs the fixer again, or a goto to Plan-Write.
That goto marks the record merged and settled (D6), so the new plan is written with D4's exemption off and no re-align follows.

Go then counts the cards the proposed entries name, counting an entry that names no card as one.
`tapestry.plan_ahead.realign_cap` defaults to 8 cards, and a value below 1 is refused, naming the key.
At or under the cap, Go records each entry through `lym loom decision add`'s writer, with the amends-plan flag on every entry.
So an entry that names no card routes through the `amendment_target` too (D5 step 8), where Plan-Review checks that some card carries it.
Go records under the label `ahead-align`, a new constant beside `decisionByArbiter` in `internal/loomcli/decision.go`.
The label is admitted only to the in-process call from the Dependency-Await row, and the Added after Discussion heading reads `(ahead-align, <date>)`.

Over the cap, Go records no entry.
It writes the realigned mark with no entries, marks the plan-ahead record merged and sets the merge record's aligned tip (D5 step 7), then ends the row Stuck for the parent.
The Stuck names the way forward: record the calls with `lym loom decision add --amends-plan`, then `lym loom resume`, or `lym loom goto --to Plan-Write`.
Its text names the re-align report's path and says that a resume with no call recorded drops the report's proposals.
The resume re-runs only D5's step 5 gate and step 8, so it routes to Plan-Burler-Review without spawning a fixer.
The goto plans with D4's exemption off.

A dependency that landed as its plan said yields no entry.

Bound: the cap counts the cards changed, so one broad entry cannot pass a large change under it, and nothing over the cap is recorded before a human looks.

Rationale: the decision record's added entries and the plan amendment record are the existing way to change a run's design after approval.
Plan-Review then re-checks the cards against the amended record.

### Added after Discussion (parent, 2026-11-29): The bare 'Not for now' bullet cuts nothing

Decision: Finding F21: the bullet 'Not for now (operator, 2026-11-28)' was the note's hold on starting the work at all. The operator released the entry as a motif task on 2026-11-29, which lifts that hold. It cuts no part and no bound of the design; the writer drops the Open risks line about it.

Rationale: The orch put the entry to the operator on 2026-11-29 as a motif release and the operator approved it; the bullet dated from the day before, when the operator held the work back.

### Added after Discussion (arbiter, 2026-11-29): The entry's 'Not for now' bullet cuts nothing

Decision: The bare bullet 'Not for now (operator, 2026-11-28)' at the end of the board entry's Bounds cuts no bound, part or decision of this record: plan-ahead as the entry's Design, One dependency list, A parked run and Bounds sections describe it is in scope in full. Replace the second Open risks bullet (the one beginning 'The entry's `## Bounds` ends with a bare bullet') by nothing: delete it, keep the first Open risks bullet, and change no Decision on account of the bullet. Correct the support log's Q11 to read settled by this entry.

Rationale: The board history shows the bullet was written when the entry was created on 2026-11-28 as a Note with an Idea section, where it stood beside a since-removed bound asking for an after-the-fact re-plan threshold. The operator then replaced that bound with the up-front choice in today's first Bounds bullet, rewrote the Idea as a Design marked operator, promoted the note to a task on 2026-11-29 and released it. The bullet is a leftover of the note's deferral, which the promotion and release lift, and the threshold it may have deferred is already replaced by the up-front choice, so either reading cuts nothing of the current design and nothing widens the scope.

### Added after Discussion (arbiter, 2026-11-29): Discussion review accepted at round 3 with F1 to F3 answered in place

Decision: The three open round-3 findings are answered by the record as it stands: F1 by D6's resuming interval, slot rule, Run-Shed bypass under --resume-parked and the dobby's own resume cap; F2 by D5 step 4's one branch-point rule for pairMergeBase and gitFacts, the skip on a scope of off or deferred, and the admission of lym drift capture and lym drift defer at a Dependency-Await capture halt; F3 by D6's goto admission for a parked running run and the park-mark clear in GotoAdmitted after the move. The implementing plan also meets two requirements the record already states but whose mechanism the review did not check. First, D2's bound that the snapshot wait ends at tapestry.plan_ahead.snapshot_wait_min holds: a run that yields on an unapproved snapshot is re-called until that wait passes, even after Run-Shed has respawned its driverless running child respawnCap times with no status write between (internal/battenshed/innerrun.go), and a test reaches the wait verdict past that count. Second, every way forward D5 step 8's Stuck on gate findings with no amending entry names is admitted at that Stuck: settledSegmentGuard (internal/loomcli/settledguard.go) refuses a goto to Plan-Burler-Review while Plan-Bouncer's settle record is live and no newer plan amendment record exists, so that Stuck names the goto to Plan-Burler-Review only after an amending entry is recorded, or not at all, beside the decision-add-then-resume and goto-to-Plan-Write ways forward. The second Open risks bullet stays deleted as the two earlier added entries order.

Rationale: Round 3 is at the review's hard cap. Each finding's fix rests on code facts checked against the tree: shedengine.Goto refuses StateRunning before the guard and runs Admitted once the move is written under the run lock; Run-Shed's respawn count lives in its saved memory record and resets only on a status write or a state change; the dobby run view judges with an empty Aside; gitFacts takes fabric.MergeBase of the local parent; landingshed.ReadMergeRecord exists and landingshed imports no drift package; deferAdmitted and CheckMainCapture key on CaptureHaltPrefix. The two added requirements restate D2's own bound and PATTERN-refusal-way-forward, which the review found unmet on unchanged text below its incremental bar, so they widen no scope and choose no design the plan must not choose itself.

## Constraints

- PATTERN-shed-recipe-registry:
  - the three rows run on producers registered in the one `shedrecipe` map;
  - Ahead-Await and Dependency-Await decide their off in their own call, because it reads a record;
  - Dependency-Await declares `on_reroute: Plan-Burler-Review`;
  - dobby tells the plan-ahead case by the recipe's rows, never its name.
- PATTERN-run-fsm: `Parked` is a `runfsm` state derived from the inputs `pairteardown.ReadRun` reads, with its order and act answer in D6.
- PATTERN-fabric-boundary and PATTERN-gitrepo-client-boundary: the snapshot read, the origin read of the plan-ahead record, the parent catch-up and the merge run through fabric.
- PATTERN-config-layers and PATTERN-config-key-names:
  - `beam.plan_ahead` is a per-task beam setting read through dobbyengine's one lookup;
  - `tapestry.plan_ahead.check_model`, `tapestry.plan_ahead.realign_cap` and `tapestry.plan_ahead.snapshot_wait_min` are loom row settings read through the row's setting lookup;
  - `check_model` defaults to the value of `tapestry.plan.reviewer_model`, its first entry when that value is a list, `realign_cap` to 8 and `snapshot_wait_min` to 60, and the last two refuse a value below 1;
  - every message names a key in full through configengine's key-name helper.
- PATTERN-tolerant-records and PATTERN-sole-parsers:
  - the plan-ahead record is JSON at `_lym/loom/plan-ahead.json`, with one parser, read and rewritten through `state.ReadJSON` and `state.UpdateJSON`, which keep unknown keys;
  - the re-align report has one parser and refuses no unknown key.
- PATTERN-stencil-ownership: the check session's prompt and the fixer mode's wording are stencils read through `stencilstore`.
- PATTERN-refusal-way-forward: each new Stuck and refusal names its way forward, and a test reaches it.
  They are the re-align cap, an unreadable snapshot, gate findings with no amending entry, a code-branch commit that blocks the merge, a fork point holding an owed landing tip or another commit the parent's upstream lacks that blocks the merge, a refused or failed re-capture, a fixer report that fails Go's check, a goto to Ahead-Check after a code commit, a goto whose park-mark clear fails after the move, a parked run's resumes reaching the cap, a hand run of a parked run, and a `--resume-parked` pass the dobby does not drive.
- Fact (`internal/shedengine/doc.go`, `internal/sheddriver/doc.go`): a Yield persists nothing and leaves the run at its row, still running, and it ends the pass with `ExitYield`.
  So D6's park mark is the persisted fact.
- Fact (`internal/shedengine/reroute.go`): a row reroutes at most `rerouteCap` times since that row's latest Done.
- Fact (`internal/dobbyengine/starts.go`, `slotsTaken`): a paused or halted run takes a slot today.
  The run view's `NoSlot` and `EntryEnded` and the dobby state record's `OwnedElsewhere` are the exemptions.
- Fact (`internal/boardengine/dependency.go`): Pending counts a slug absent from the board as met.
- Fact (`internal/driftengine/doc.go`): a main capture moves a non-empty baseline to a numbered backup and never overwrites it.
- Fact (`internal/driftengine/checkmain.go`): `CheckMainCapture` admits a main capture only at Drift-Baseline or a blocked Drift-Await, and only with HEAD equal to the branch point.
  Its callers take the branch point from two readers, each the merge base with the local parent today:
  `pairMergeBase` in `internal/loomcli/driftwiring.go`, which also feeds the Drift-Baseline producer's `BranchPoint` seam, and `gitFacts` in `internal/driftcli/wiring.go`.
  D5 adds a running Dependency-Await and one blocked on a capture halt to its rows, and has both callers read the merge record's merged tip once a merge record exists.
- Fact (`internal/driftengine/verbs.go`): `deferAdmitted` admits `lym drift defer` only at a blocked row:
  Drift-Await, a Drift-Baseline capture halt, a defer halt of its listed rows, or a listed row whose recorded scope is on and whose baseline check reports a fault.
  D5 adds a Dependency-Await capture halt.
- Fact (`internal/shedengine/goto.go`): `shedengine.Goto` refuses a running run before the recipe's guard runs, and a written goto leaves the run paused.
  Its `Admitted` hook runs once the move is written, still under the run lock.
- Fact (`internal/battenshed/innerrun.go`): Run-Shed respawns a driverless running child at most `respawnCap` times with no write of its status file between.
- Fact (`internal/fabricengine/merge.go`, `internal/gitrepo/merge.go`): Parent-Align's merge-in runs `git merge --ff --no-commit`.
  So it fast-forwards a HEAD that is an ancestor of the merged tip to that tip, and moves no local parent ref.
  The rows "a fast-forward moves HEAD and stages nothing" and "merge.ff=false does not suppress a fast-forward" of `internal/gitrepo/merge_integration_test.go` pin that result.

## Auto-mode assumptions

- D1: `beam.plan_ahead` defaults to on, and a discussed tapestry entry counts like a jacquard task.
- D2: the up-front estimate is an agent's verdict, and the snapshot wait defaults to 60 minutes.
- D3: a `wait` verdict parks B at Ahead-Await rather than returning it to the ready queue.
- D6: parked runs are bounded by `beam.max_runs`, through D1's start.
- D7: the re-align goes through Go-recorded decision entries and the Plan-Review ring, and the cap defaults to 8 cards.
- D10: the term stays "parked run", with the glossary telling it apart from a parked driver.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - over-cap-stuck-lost-after-mark (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D5: Dependency-Await parks while a dependency is pending. Tier1.
  - Once none is pending, it merges the parent from origin's tip and writes the merge record with the merged tip as aligned tip.
  - It keeps its fixer attempts apart from Parent-Align's.
  - When `drift.enabled` is on, its re-capture passes through the detached child as well as in this process, with the local parent branch behind origin too, and Drift-Await then finds the capture's head equal to HEAD.
  - A recorded drift scope of off or deferred skips the re-capture.
  - At the row blocked on a refused re-capture, `lym drift capture` and `lym drift defer` are each admitted, and the `lym loom resume` after either goes on to step 5.
  - Re-entered while its capture holds the capture lock, it waits for that capture to end and starts no other.
  - It returns Stuck with `Reroute` set, which sends the run to Plan-Burler-Review, when the plan amendment record exists, and keeps `ahead_of` set until its Done on re-entry.
  - Re-entered with its settled mark set and the plan amendment record present, it routes to Plan-Burler-Review again.
  - It is Stuck, with a way forward, on gate findings with no amending entry.
  - Re-entered after D7 recorded its entries, it records none again, spawns no fixer and goes on to step 7.
- D5: one table-driven Tier1 test reaches each new Stuck of the rows and checks its way forward.
  The rows are the re-align cap, the unreadable snapshot, gate findings with no amending entry, a code-branch commit that blocks the merge, a fork point holding an owed landing tip that blocks the merge, a fork point holding a hand commit of the parent that blocks the merge, a refused re-capture and a fixer report that fails Go's check.
  The merge's three Stuck rows are driven at Ahead-Await too.
- D7: a re-align report whose entries name more cards than `tapestry.plan_ahead.realign_cap` ends the row Stuck with no entry recorded, naming the way forward. Tier1.
  - The row has written the realigned mark with no entries and marked the record merged.
  - After a hand-recorded amending entry, the resumed row routes to Plan-Burler-Review without spawning a fixer.
  - Under the cap, each entry is recorded with the amends-plan flag, one naming no card too, under a heading reading `(ahead-align, <date>)`.
  - A report in which a gate finding, one naming no card too, is covered by no entry ends the row Stuck, naming its way forward.
  - The over-cap Stuck's text names the re-align report's path.
- D7 Review: the `ahead-align` fixer stencil tells the fixer to propose entries in its report, naming the cards each changes and covering every gate finding.
  It also tells the fixer to edit no card or record body.
- The new settings load their defaults: `tapestry.plan_ahead.check_model` takes `tapestry.plan.reviewer_model`'s value, or its first entry for a list, `realign_cap` 8 and `snapshot_wait_min` 60. Tier0.
  A `realign_cap` of 0 is refused, naming the key.
