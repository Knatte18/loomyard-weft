## Goal

Plan-Write reads the snapshots as design context, and the plan gate admits refs a snapshot plan creates

Takes: plan-ahead-check's record parser and snapshot layout, and the merged mark ahead-await-merge writes. It builds every bullet of D4.
Delivers: Plan-Write's table in internal/loomengine/plan.go and contracts/stencils/loom/loom-template-plan.md gaining the snapshot directories as inputs while the record exists and is not marked merged, as design context, never scope; the Plan-Review profile keeping B's decision record as its answer key with the snapshots as context; the stencil telling the writer to cite a dependency's created symbol by its plain glyph; the plan gate reading a ref as present when a snapshot plan creates it (a Create target's unit and member, a Rename pair's New side, a created file), passing path-missing and the glyph resolve pass, only while the record exists and is not marked merged.
Exports: A switch on the plan gate's context that sets the snapshot exemption aside, which dependency-await-realign's step 5 gate run turns off.

## Scope

The part changes these packages:

- internal/loomengine (about 40 changed lines)
- internal/loomshed (about 250 changed lines)
- internal/planparser (about 120 changed lines)
- internal/planglyph (about 120 changed lines)
- contracts/stencils (about 25 changed lines)

## Decisions

### D4 — B's Plan rows read the snapshots as design context

- Plan-Write's table in `internal/loomengine/plan.go` and its stencil `contracts/stencils/loom/loom-template-plan.md` gain the snapshot directories as inputs.
  They are inputs only while the plan-ahead record exists and is not marked merged, so a Plan-Write after D3's merge reads none.
  They are design context the plan builds on, never scope.
- The Plan-Review profile's answer key stays B's decision record, and the snapshots join as context.
- B's cards name what a dependency creates by its plain glyph or path, never by the dependency's `plan:` handle.
  An example is `<unit>#<Member>` for the dependency's `plan:<unit>#<Member>`.
- B's plan gate reads a ref as present when a snapshot plan creates it: the unit and member of a Create target, the `New` side of a Rename pair, or a created file.
  Such a ref passes `path-missing` and the glyph resolve pass.
- The exemption holds while the plan-ahead record exists and is not marked merged.

Bound: the exemption covers only refs a snapshot plan creates.
It ends when the record is marked merged.
From D5's merge on, the gate checks every ref against the merged tree, where a ref A built as planned resolves unchanged.

Rationale: B's cards edit symbols A has not built yet, and without the exemption every such card fails `path-missing`.
That holds because the plan gate checks a target's path on disk and `internal/planglyph` resolves member glyphs (`contracts/specs/loom-plan-spec.md`).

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
  - rename-old-side-from-snapshot-unresolved (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D4: B's plan gate passes a card that edits a glyph a snapshot plan creates while the record is not marked merged. Tier1.
  It reports `path-missing` for the same card once the record is marked merged and the merged tree lacks the symbol, and passes it when the tree has it.
- D4 Review: `contracts/stencils/loom/loom-template-plan.md` names the snapshot directories as design context, never scope.
  It also tells the writer to cite a dependency's created symbol by its plain glyph.
