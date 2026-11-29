## Goal

Ahead-Await and the DependencyAwait engine: park on a pending dependency, then merge the parent and set the aligned tip

Takes: plan-ahead-check's record, parser, snapshots, ahead_of setter and row names. Of D2 it builds: the park at Ahead-Await on a wait verdict; the refusal of a goto to Ahead-Check once B's code branch holds a commit of its own, with the way forward of a goto to Plan-Write or a later row; and the first requirement of the round-3 Added after Discussion entry, that a run yielding on an unapproved snapshot is re-called until snapshot_wait_min passes even after Run-Shed has respawned its driverless running child respawnCap times with no status write between (internal/battenshed/innerrun.go), with a test reaching the wait verdict past that count. Of D3 it builds every bullet. Because D3 merges as D5's step 3 does and relies on D5 step 4's branch point, it builds of D5: the DependencyAwait engine; the Dependency-Await row between Plan-Bouncer's Done and Drift-Await, registered in the shedrecipe map with on_reroute: Plan-Burler-Review in contracts/recipes/jacquard-recipe.yaml; step 1; step 2's park; step 3 whole, its park-mark clear committed alone first, the catch-up from origin through fabric, parentMergeTip with takeOwedLocal off, the ancestor check and its three Stuck kinds with their ways forward, Parent-Align's merge step alone from internal/landingshed, the merge record and the merged tip mark; and of step 4 only the branch-point rule, the merge record's merged tip when a merge record exists, otherwise the merge base with the local parent, in pairMergeBase (internal/loomcli/darnwiring.go) and gitFacts (internal/driftcli/wiring.go, reading landingshed.ReadMergeRecord). Of D6 it builds the park mark's first bullet, written and committed before a DependencyAwait row yields on a pending dependency unless the committed HEAD already holds it, and the clears at D3's merge and D5 step 3. Until dependency-await-realign lands, Dependency-Await after step 3 marks the record merged and settled, sets the aligned tip and is Done.
Delivers: The Ahead-Await and Dependency-Await rows on the DependencyAwait engine, each deciding its off in its own call; Plan-Bouncer's on_done set to Dependency-Await; the merge step exported from internal/landingshed for a caller outside Parent-Align; the shared branch-point rule in both readers; the tier1 tests the two criteria name, the merge's three Stuck rows driven at Ahead-Await included.
Exports: The DependencyAwait engine with its park, merge and mark-writing steps as seams dependency-await-realign extends with steps 4 to 8; the park mark in the plan-ahead record, read from the records checkout's committed HEAD; the exported Parent-Align merge step.

## Scope

The part changes these packages:

- internal/loomshed (about 750 changed lines)
- internal/landingshed (about 150 changed lines)
- internal/loomcli (about 150 changed lines)
- internal/driftcli (about 50 changed lines)
- internal/shedrecipe (about 50 changed lines)
- contracts/recipes (about 25 changed lines)
- internal/battenshed (about 60 changed lines)
- internal/reportengine (about 5 changed lines)

## Decisions

### D2 — Ahead-Check decides up front whether B plans ahead

`Ahead-Check` is a new row between Record-Seed and Drift-Baseline.

- On entry, when it finds a plan-ahead record holding a verdict, it removes that record whole and clears B's plan-ahead mark (D9).
  It does so before it writes a new record or none.
  A record that holds no verdict, only the first snapshot yield's time, is a re-call after a yield and is kept.
- When every dependency has landed, it writes no plan-ahead record and is Done at once.
- A dependency that no longer counts as planned under D1 gives the verdict `wait`, with no check session, and B parks at Ahead-Await (D3).
  This is the case where the dependency was sent back past approval between B's start and this row.
- For each other unlanded dependency, the row snapshots that dependency's decision record and plan into B's `_lym/loom/ahead/<slug>/`.
  It reads them through fabric from the dependency's records branch: the local tip when the dependency's pair stands on this machine, otherwise origin's.
- When the dependency's records branch tip cannot be read, locally or at origin, the row is Stuck.
  Its way forward is `lym fabric pull` in the prime, then `lym loom resume`.
- A snapshot whose plan overview lacks `approved: true` (`planparser.SetApproved`'s flag), while the dependency still counts as planned, means its push is owed.
  The row records the time of its first such yield in the plan-ahead record and yields.
  A yield ends the pass with `ExitYield` (`internal/sheddriver/drive.go`, `internal/sheddriver/doc.go`), and the dobby's next pass re-calls the row.
  Once `tapestry.plan_ahead.snapshot_wait_min` has passed since that first yield, the row gives the verdict `wait` with the reason `snapshot plan not approved`, and B parks at Ahead-Await.
- It spawns one check session from the stencil `contracts/stencils/loom/loom-template-ahead-check.md` (new), with its model at `tapestry.plan_ahead.check_model`.
  The session reads B's decision record and every snapshot.
  It estimates how much of what B builds on each dependency that dependency's change will reshape: parts its record leaves open or names as risks, and cards likely to move.
  It writes a verdict of `ahead` or `wait` to its verdict file, with a reason per dependency, and edits nothing else.
- Go writes the plan-ahead record at `_lym/loom/plan-ahead.json`.
  The record holds the dependencies, each snapshot's source tip, the verdict and its reasons, and the first snapshot yield's time.
  Later it holds the marks D5 and D6 write: the park mark, the merged tip, the realigned mark, the merged mark and the settled mark.
  It is read and rewritten only through its one parser in `internal/loomshed`, over `state.ReadJSON` and `state.UpdateJSON`, which keep unknown keys.
- Go writes B's plan-ahead mark (D9) for those dependencies when it writes the verdict.

Bound: the verdict is taken once, before any plan is written.
A goto back to Ahead-Check starts over: the row removes the old record whole, then takes a fresh snapshot and verdict, or writes no record when every dependency has landed.
A goto to Ahead-Check is refused once B's code branch holds a commit of its own, since D5's merge and re-capture rest on B holding no code change.
That refusal's way forward is a goto to Plan-Write or a later row.
The snapshot wait ends at `tapestry.plan_ahead.snapshot_wait_min`, so a dependency whose plan push never lands cannot keep B yielding.
No later row reopens the verdict.

Rationale: the operator put the choice up front, so that no plan is written ahead and then thrown away.
The estimate is a reading of documents, so it needs an agent.

### D3 — A wait verdict parks B before it plans

`Ahead-Await` is a new row right after Ahead-Check, on the `DependencyAwait` engine D5 defines.

- When the plan-ahead record is absent, its verdict is `ahead`, or it is marked settled, the row is Done at once.
  It decides this in its own call, as a row whose off reads more than a config key does.
- On `wait`, B parks (D6) until no dependency in B's current `depends_on` is pending, as D6's resume rule reads it.
- B then merges its parent as D5's step 3 does.
  It marks the plan-ahead record merged and settled, sets the merge record's aligned tip to the merged tip, clears its plan-ahead mark, and goes on to Drift-Baseline and Plan-Write.
  No re-align fixer runs, because no plan exists yet.

Bound: B then plans from the landed code, as it would have after a later start.
The aligned tip makes later rows read the parent's changes from the merged tip, not from B's fork point (`internal/landingshed/fixer.go`).
Drift-Baseline's capture passes after the merge, because the merge-in fast-forwards B's HEAD, which step 3 admits only as an ancestor of the merged tip, to that tip, which the capture's branch point then reads (D5 step 4).

Rationale: B has already started by the time Ahead-Check runs.
Parking it holds no run place and no window, which matches waiting as today, and it keeps one park mechanism for both rows.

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

## Acceptance criteria

- D2: Ahead-Check writes no plan-ahead record when every dependency has landed. Tier1, over a hubforge hub, with the check session's verdict file given.
  - With an unlanded dependency it snapshots that dependency's record and plan, and writes the record and B's `ahead_of`.
  - It yields when the snapshot's plan is not approved while the dependency's status is past approval, and its re-call after the yield keeps the record's first-yield time.
  - Past `tapestry.plan_ahead.snapshot_wait_min` since its first yield, it writes `wait` with the reason `snapshot plan not approved`, and the run parks at Ahead-Await.
  - It writes `wait` with no session when the dependency's status is back at Plan-Write.
  - After a goto back to it with every dependency landed, it leaves no plan-ahead record and B's `ahead_of` cleared.
  - A goto to it after B's code branch holds a commit of its own is refused, naming its way forward.
- D3: on a `wait` verdict Ahead-Await parks. Tier1.
  - After the dependency lands it merges the parent, marks the record merged and settled, sets the merge record's aligned tip to the merged tip, clears `ahead_of` and is Done without spawning a fixer.
  - Drift-Baseline's capture after that merge passes through the detached child as well as in this process, with the local parent branch behind origin too.
  - On `ahead` or no record it is Done at once, and a later Dependency-Await on the settled record is Done without merging again.
