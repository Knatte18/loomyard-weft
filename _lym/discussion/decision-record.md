## Goal

Ahead-Check snapshots a dependency's record and plan and takes the plan-ahead verdict; the board marks ahead_of

Takes: The Sketch's D2 and D9 as the record states them. Of D2 it builds: the Ahead-Check row between Record-Seed and Drift-Baseline in contracts/recipes/jacquard-recipe.yaml, registered in the one shedrecipe map; its entry step that removes a record holding a verdict and clears ahead_of, and keeps a record holding only the first-yield time; no record when every dependency has landed; the snapshot of each unlanded dependency's decision record and plan into _lym/loom/ahead/<slug>/ through fabric from the dependency's records branch, local tip when its pair stands here, otherwise origin's; the Stuck on an unreadable tip with the way forward lym fabric pull then lym loom resume; the yield on a snapshot plan lacking approved: true while the dependency counts as planned, recording the first yield's time; the wait verdict past tapestry.plan_ahead.snapshot_wait_min with the reason snapshot plan not approved; the wait verdict with no session for a dependency that no longer counts as planned; the check session from contracts/stencils/loom/loom-template-ahead-check.md (new) at tapestry.plan_ahead.check_model; writing B's ahead_of with the verdict. It leaves to ahead-await-merge D2's goto refusal after a code commit, the park at Ahead-Await and the re-call past Run-Shed's respawnCap that the round-3 added entry requires. Of D9 it builds every bullet. The record's second Open risks bullet is superseded by the three Added after Discussion entries, which delete it and change no decision: the part carries it only because the record still holds it, and builds nothing on it.
Delivers: The Ahead-Check row and its tier0 and tier1 tests; the plan-ahead record at _lym/loom/plan-ahead.json with its one parser in internal/loomshed over state.ReadJSON and state.UpdateJSON, keeping unknown keys, whose shape holds every field D2's record bullet names: the dependencies, each snapshot's source tip, the verdict and its reasons, the first snapshot yield's time, and the park mark, merged tip, realigned mark, merged mark and settled mark that later parts write; the settings tapestry.plan_ahead.check_model and tapestry.plan_ahead.snapshot_wait_min through the row's setting lookup, check_model defaulting to tapestry.plan.reviewer_model or its first entry, snapshot_wait_min to 60 and refusing a value below 1, each message naming the key through configengine's key-name helper; the board task field ahead_of with its own setter, committed and pushed like a status transition and never through SetRunStatus, joined to replayFields, carried by every other writer, cleared on cancel, discard and landing, and rendered in the At cell and design-doc meta line as parked ahead of <slug> when the status names one of the DependencyAwait rows Ahead-Await and Dependency-Await, and plans ahead of <slug> otherwise.
Exports: The plan-ahead record type, its path and its parser in internal/loomshed; the snapshot directory layout _lym/loom/ahead/<slug>/; the row name Ahead-Check; the two settings; the boardengine Task field ahead_of and its setter; the row names Ahead-Await and Dependency-Await as the board's render reads them, which ahead-await-merge registers on the DependencyAwait engine.

## Scope

The part changes these packages:

- internal/loomshed (about 650 changed lines)
- internal/shedrecipe (about 40 changed lines)
- contracts/recipes (about 10 changed lines)
- contracts/stencils (about 70 changed lines)
- internal/loomengine (about 80 changed lines)
- internal/fabricengine (about 100 changed lines)
- internal/boardengine (about 350 changed lines)
- internal/loomcli (about 80 changed lines)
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

### D9 — The board marks a run planning or parked ahead

- A task entry gains the field `ahead_of`: the slugs B plans or parks ahead of.
- B's run writes it through a board setter of its own, committed and pushed like a status transition.
  It never rides `SetRunStatus`, which writes nothing when the status is unchanged.
  Ahead-Check sets it, and Ahead-Check's entry (D2) and D3's or D5's clear step clear it.
- Every path that clears an entry's run status clears it too: cancel, discard and landing.
- `ahead_of` joins `replayFields` in `internal/boardengine/replay.go`, so a Bolt replay merges a local set or clear onto a moved origin.
  Every other board writer carries the field through a rewrite.
- The board renders it beside the status, in the At cell and in the design-doc meta line, slugs comma-joined.
  It reads `parked ahead of <slug>` while the status names a `DependencyAwait` row, and `plans ahead of <slug>` otherwise.
- The field is a run fact like the status, never a change to the entry's body or scope.

Rationale: the operator asked for the mark, and D8's chain bound reads the same field.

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

- The entry's `## Bounds` ends with a bare bullet, "Not for now (operator, 2026-11-28)".
  This record reads it as the reason the entry runs motif and is stored as a Sketch, not as a cut of any bound or part.
  This is for the parent to confirm.

## Acceptance criteria

- D2: the plan-ahead record, rewritten through `state.UpdateJSON`, keeps an unknown key. Tier0.
- D2 Review: `contracts/stencils/loom/loom-template-ahead-check.md` (new) tells the session to read B's record and every snapshot.
  It tells it to write `ahead` or `wait` to its verdict file with a reason per dependency, and to edit nothing else.
- D9: the board's At cell and meta line render `plans ahead of <slug>` for an entry with `ahead_of` whose status names a plan row. Tier0.
  - They render `parked ahead of <slug>` when the status names a `DependencyAwait` row.
  - Cancelling, discarding or landing the run clears `ahead_of`.
  - A board rewrite by another writer keeps `ahead_of`.
  - A replayed local `ahead_of` set survives a replay onto a moved origin.
