## Goal

A jacquard task B that depends on a task A plans while A still builds.
B is released once A's plan is approved, plans from A's decision record and plan,
then parks before building, holding no run place, tmux session or Konsole window.
Once A lands, B merges its parent, a fixer re-aligns B's decision record and plan with what A's change brought, and B goes on to Webster.
Only B's build waits for A.

## Scope

In scope: D1 to D10.

Out of scope:

- A darn task B, and any run whose Discussion still has to run: neither plans ahead.
- Planning ahead of a dependency that is a project, a note or a darn task: such a dependency counts only once it has landed, as today.
- Any change to what `depends_on` means for building: B builds only after each dependency has landed.

## Decisions

### D1 — B's start is derived from depends_on, with no second field

A task B may start ahead of its dependencies when all of these hold:

- Its recipe's rows hold a `Dependency-Await` row, and its run needs no Discussion: the recipe is jacquard, or tapestry on a discussed entry.
- `beam.plan_ahead` is on for B, read through dobbyengine's one per-task beam lookup.
- Each dependency has landed or counts as planned.

A dependency counts as planned when all of these hold:

- Its recipe's rows hold a Plan-Write row.
- Its board status names a producer on its recipe's main line from the `on_done` of the row carrying `approve_seam: plan` onward.
- Its own entry carries no plan-ahead mark (D9).

How the rows are read:

- Rows are read through block rows into the recipe a block runs, so a tapestry dependency's `running · Webster` places Webster in its Jacquard block.
- The main line follows `on_done` edges and never an `on_stuck` ring.
  So a dependency at Plan-Burler-Review or Plan-Burler-Fix does not count.

`beam.plan_ahead` is a boolean that defaults to `true`.
Otherwise dobby holds B on its pending dependencies as today.
`boardengine.Dependencies.Pending` keeps its meaning, which is the build condition.
The plan-ahead start is a second readiness check in dobby's start pass, beside the pending check, and it never changes what Pending returns.
The dobby view's waiting list and `heldStart`'s refusal branch (`internal/dobbyengine/view.go`, `internal/dobbyengine/starts.go`) read the plan-ahead start condition beside Pending.
So a B the plan-ahead check admits is shown ready, and its start refusal is posted.

Bound: the status read is the dependency's latest transition.
A dependency sent back past its plan approval after B's Ahead-Check does not stop B.
B plans from the snapshot D2 took, and D5's re-align meets whatever A lands.
D6's bound on parked runs also holds a plan-ahead start back.

Rationale: the operator ruled one list with one meaning.
The board status is a fact that every machine's dobby reads, and the recipe's main line turns it into "past plan approval".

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
Drift-Baseline's capture passes after the merge, because the merge-in fast-forwards B's commit-free code branch to the merged tip, which the capture's branch point then reads (D5 step 4).

Rationale: B has already started by the time Ahead-Check runs.
Parking it holds no run place and no window, which matches waiting as today, and it keeps one park mechanism for both rows.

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
3. Once none is pending, it clears the park mark and catches the parent up from origin through fabric, so a landing made on another machine is present.
   It refuses to merge when B's code branch holds a commit its parent lacks.
   The row is then Stuck naming those commits, with the way forward: move them off B's code branch, keeping them on another branch, then `lym loom resume`.
   Otherwise it runs Parent-Align's merge step alone from `internal/landingshed`, the catch-up and the merge-in, with neither the landing gate nor the parent-align fixer.
   B's code branch holds no commit of its own, so the merge-in fast-forwards and meets no conflict (Constraints).
   It writes the merge record that Parent-Align and Drift-Verify read, and the merged tip mark.
4. When `drift.enabled` is on, it re-captures the drift baseline on the merged tree through driftengine's main capture.
   `CheckMainCapture` (`internal/driftengine/checkmain.go`) admits a main capture at a running Dependency-Await row, beside Drift-Baseline and a blocked Drift-Await.
   The merge takes the parent's upstream tip and moves no local parent ref (`parentMergeTip` in `internal/landingshed/parentalign.go`).
   So the merge base with the local parent can lag HEAD.
   Once the plan-ahead record holds a merged tip, the capture's branch point is that merged tip, not `pairMergeBase` (`internal/loomcli/driftwiring.go`).
   The fast-forward leaves HEAD at the merged tip, so the HEAD check passes.
   The capture moves the old baseline to a backup, and Drift-Await then finds the capture's head equal to HEAD.
   A re-entry re-runs the capture only when no passed capture on the merged tip exists.
   A refused or failed capture ends the row Stuck with the capture's own refusal and its way forward.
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

### D6 — A parked run holds no run place, session or window

The park mark:

- Before a `DependencyAwait` row yields on a pending dependency, it writes a park mark naming the row into the plan-ahead record and commits it, unless the records checkout's committed HEAD already holds the mark.
  A later pass's yield finds the committed mark and writes nothing.
  A yield persists nothing in shed, so the park mark is the persisted fact.
- `pairteardown.ReadRun` reads the park mark from the committed HEAD of the pair's records checkout when the pair stands on this machine, never from the working file.
  Otherwise it reads it through a new fabric read of the plan-ahead record at the tip of the run's records-branch remote-tracking ref.
  That read sits beside `OriginRunStatus` in `internal/fabricengine/originreads.go`.
- `internal/runfsm` gains the state `Parked`, placed in `order` below Landed, Cancelled, Cancelling and Paused, and above Halted, Landing and Running.
  So a cancel or a pause of a parked run reads as such, and a parked run, whose shed state stays running, never reads as running.
- `runfsm.Act` answers a `Parked` run with a wait, under a new reason `parked`.
  Its refusal says the run is parked at its row until its dependencies land.
  Its way forward is to wait for the owner machine's dobby to resume it once they land, to move it with `lym loom goto` in the task worktree, or to cancel it.
- `runfsm.Aside` gains `Park`, which reads a parked run as not parked.
  `lym loom goto`, `lym batten cancel`, the discard and the dobby's resume pass set it aside.
  `lym batten run` and `lym loom resume` do not, so a hand run of a parked run is refused with that way forward.
- Every reader takes the state from `runfsm.Judge` (PATTERN-run-fsm).

The park mark is cleared on these paths and no other:

- D3's merge and D5's step 3, once no dependency is pending;
- a goto out of a `DependencyAwait` row, which clears it before it moves the run;
  a goto from Dependency-Await to Plan-Write once the record holds a merged tip also marks the record merged and settled, since the new plan is written against the merged tree;
- a cancel and a discard, which clear `ahead_of` with it (D9);
- Ahead-Check's entry, which removes the old plan-ahead record whole (D2).

How the dobby treats a parked run:

- A run judged `Parked` takes no slot under `beam.max_runs`.
  Its run view sets `NoSlot`, as an unheld pawl run's does today.
- Only after it reads the committed park mark through `runfsm.Judge`, the dobby ends the run's processes through `internal/runproc`, its reed session through reed, and its Konsole window.
  A crash before the mark's commit leaves a running run that the dobby drives again.
  A crash after it leaves a parked run whose session the dobby closes on its next pass.
- The dobby's pass planning and its run notices skip it.
  So it is never re-driven, and it is never reported as a dead driver.
- The hub start, beam start and hibernate-wake reopen paths leave it closed.
- Its pair stays on disk, local, and is never torn down or handed to origin.

How it resumes:

- On each pass the dobby resumes every parked run for which `boardengine.Dependencies.Pending`, over B's current `depends_on`, lists none.
  A dependency added to `depends_on` after Ahead-Check is waited on like any other, with no snapshot.
  It skips a run that a pause or hold covers, as `PauseCovers` does for starts.
- It does so before it starts any new task, under the same `beam.max_runs` count.
- It reopens the run's session and window as a start does and drives the run with `Parked` set aside.
  The row then finds no dependency pending and goes on: at D3's merge for Ahead-Await, and at D5's step 3 for Dependency-Await.
  A crash before that step clears the mark leaves the run parked with nothing pending, so the next pass resumes it again.
- A parked run that finds no free slot is first in line for the next one.

Bound: only the owner machine's dobby resumes a parked run.
A dependency that leaves the board counts as met, as Pending counts it, and D7's cap catches the large re-align that follows.
A dependency that never lands keeps B parked: nothing times out, and the parent can still move the run by goto or cancel, each of which clears the park mark.
The dobby makes no plan-ahead start (D1) while its runs whose entry carries `ahead_of`, planning ahead or parked, number `beam.max_runs` or more.
It holds such a B on its pending dependencies as today.
A run planning ahead that parks keeps its `ahead_of`, so parked runs, each with its pair and baseline on disk, never outnumber the run places.

Rationale: these are the operator's rules for a parked run.
B was released when it began planning, so it never rejoins the back of the ready queue.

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

### D8 — One parked run per chain

The planned-dependency rule in D1 refuses a dependency whose entry carries a plan-ahead mark.
B's mark clears only once B's Dependency-Await has merged and B's re-aligned plan is approved.
So C, which depends on B, may plan ahead only then, from a plan re-aligned against A's landed code.

Rationale: each link planned ahead of landed code adds error, and the mark is a board fact that every machine's dobby already reads.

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

### D10 — The glossary gains the parked run

`internal/heddleengine/glossary.md` gains this line:
`- **parked run**: a run held at a dependency wait row until its dependencies land, holding no run place, session or window; a halted run whose live driver waits for the resume line has a parked driver and is not a parked run. Never: sleeping run, suspended run, parked run for a halted run.`

Rationale: the parked run is a new lym term that the board, records and agents will use.
lym already says a halted run's driver has parked (`driver_not_parked` in `internal/loomcli/resume.go`), so the line names both senses.

### Added after Discussion (parent, 2026-11-29): The bare 'Not for now' bullet cuts nothing

Decision: Finding F21: the bullet 'Not for now (operator, 2026-11-28)' was the note's hold on starting the work at all. The operator released the entry as a motif task on 2026-11-29, which lifts that hold. It cuts no part and no bound of the design; the writer drops the Open risks line about it.

Rationale: The orch put the entry to the operator on 2026-11-29 as a motif release and the operator approved it; the bullet dated from the day before, when the operator held the work back.

### Added after Discussion (arbiter, 2026-11-29): The entry's 'Not for now' bullet cuts nothing

Decision: The bare bullet 'Not for now (operator, 2026-11-28)' at the end of the board entry's Bounds cuts no bound, part or decision of this record: plan-ahead as the entry's Design, One dependency list, A parked run and Bounds sections describe it is in scope in full. Replace the second Open risks bullet (the one beginning 'The entry's `## Bounds` ends with a bare bullet') by nothing: delete it, keep the first Open risks bullet, and change no Decision on account of the bullet. Correct the support log's Q11 to read settled by this entry.

Rationale: The board history shows the bullet was written when the entry was created on 2026-11-28 as a Note with an Idea section, where it stood beside a since-removed bound asking for an after-the-fact re-plan threshold. The operator then replaced that bound with the up-front choice in today's first Bounds bullet, rewrote the Idea as a Design marked operator, promoted the note to a task on 2026-11-29 and released it. The bullet is a leftover of the note's deferral, which the promotion and release lift, and the threshold it may have deferred is already replaced by the up-front choice, so either reading cuts nothing of the current design and nothing widens the scope.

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
  They are the re-align cap, an unreadable snapshot, gate findings with no amending entry, a code-branch commit that blocks the merge, a refused or failed re-capture, a fixer report that fails Go's check, a goto to Ahead-Check after a code commit, and a hand run of a parked run.
- Fact (`internal/shedengine/doc.go`, `internal/sheddriver/doc.go`): a Yield persists nothing and leaves the run at its row, still running, and it ends the pass with `ExitYield`.
  So D6's park mark is the persisted fact.
- Fact (`internal/shedengine/reroute.go`): a row reroutes at most `rerouteCap` times since that row's latest Done.
- Fact (`internal/dobbyengine/starts.go`, `slotsTaken`): a paused or halted run takes a slot today.
  The run view's `NoSlot` and `EntryEnded` and the dobby state record's `OwnedElsewhere` are the exemptions.
- Fact (`internal/boardengine/dependency.go`): Pending counts a slug absent from the board as met.
- Fact (`internal/driftengine/doc.go`): a main capture moves a non-empty baseline to a numbered backup and never overwrites it.
- Fact (`internal/driftengine/checkmain.go`): `CheckMainCapture` admits a main capture only at Drift-Baseline or a blocked Drift-Await, and only with HEAD equal to the branch point.
  D5 adds Dependency-Await to its rows and reads the branch point as the merged tip once one is recorded.
- Fact (`internal/fabricengine/merge.go`, `internal/gitrepo/merge.go`): Parent-Align's merge-in runs `git merge --ff --no-commit`.
  So it fast-forwards a code branch that holds no commit of its own to the merged tip, the parent's upstream tip, and moves no local parent ref.

## Auto-mode assumptions

- D1: `beam.plan_ahead` defaults to on, and a discussed tapestry entry counts like a jacquard task.
- D2: the up-front estimate is an agent's verdict, and the snapshot wait defaults to 60 minutes.
- D3: a `wait` verdict parks B at Ahead-Await rather than returning it to the ready queue.
- D6: parked runs are bounded by `beam.max_runs`, through D1's start.
- D7: the re-align goes through Go-recorded decision entries and the Plan-Review ring, and the cap defaults to 8 cards.
- D10: the term stays "parked run", with the glossary telling it apart from a parked driver.

## Open risks

- The check session's verdict quality decides how often plan-ahead pays off, and no figure for it exists yet.
- The entry's `## Bounds` ends with a bare bullet, "Not for now (operator, 2026-11-28)".
  This record reads it as the reason the entry runs motif and is stored as a Sketch, not as a cut of any bound or part.
  This is for the parent to confirm.

## Acceptance criteria

- D1: dobby's start pass starts a jacquard task, and a tapestry task on a discussed entry, whose one dependency is a tapestry or jacquard task with status `running · Webster` and no plan-ahead mark. Tier0 table test.
  The same pass holds the task in each of these cases:
  - the dependency is a darn task, a project or a note;
  - the dependency's status is Plan-Write, Plan-Burler-Review or Plan-Burler-Fix;
  - the dependency carries a plan-ahead mark;
  - `beam.plan_ahead` is off;
  - the task's entry is undiscussed tapestry;
  - the dobby's runs whose entries carry `ahead_of` number `beam.max_runs`.
  In every case `boardengine.Dependencies.Pending` still lists the unlanded dependency.
- D1: the dobby view shows a released B that the plan-ahead check admits as ready, not as held by its dependencies, and a refusal of its start is posted. Tier0.
- D2: Ahead-Check writes no plan-ahead record when every dependency has landed. Tier1, over a hubforge hub, with the check session's verdict file given.
  - With an unlanded dependency it snapshots that dependency's record and plan, and writes the record and B's `ahead_of`.
  - It yields when the snapshot's plan is not approved while the dependency's status is past approval, and its re-call after the yield keeps the record's first-yield time.
  - Past `tapestry.plan_ahead.snapshot_wait_min` since its first yield, it writes `wait` with the reason `snapshot plan not approved`, and the run parks at Ahead-Await.
  - It writes `wait` with no session when the dependency's status is back at Plan-Write.
  - After a goto back to it with every dependency landed, it leaves no plan-ahead record and B's `ahead_of` cleared.
  - A goto to it after B's code branch holds a commit of its own is refused, naming its way forward.
- D2: the plan-ahead record, rewritten through `state.UpdateJSON`, keeps an unknown key. Tier0.
- D2 Review: `contracts/stencils/loom/loom-template-ahead-check.md` (new) tells the session to read B's record and every snapshot.
  It tells it to write `ahead` or `wait` to its verdict file with a reason per dependency, and to edit nothing else.
- D3: on a `wait` verdict Ahead-Await parks. Tier1.
  - After the dependency lands it merges the parent, marks the record merged and settled, sets the merge record's aligned tip to the merged tip, clears `ahead_of` and is Done without spawning a fixer.
  - Drift-Baseline's capture after that merge passes, with the local parent branch behind origin too.
  - On `ahead` or no record it is Done at once, and a later Dependency-Await on the settled record is Done without merging again.
- D4: B's plan gate passes a card that edits a glyph a snapshot plan creates while the record is not marked merged. Tier1.
  It reports `path-missing` for the same card once the record is marked merged and the merged tree lacks the symbol, and passes it when the tree has it.
- D4 Review: `contracts/stencils/loom/loom-template-plan.md` names the snapshot directories as design context, never scope.
  It also tells the writer to cite a dependency's created symbol by its plain glyph.
- D5: Dependency-Await parks while a dependency is pending. Tier1.
  - Once none is pending, it merges the parent from origin's tip and writes the merge record with the merged tip as aligned tip.
  - It keeps its fixer attempts apart from Parent-Align's.
  - When `drift.enabled` is on, its re-capture passes, with the local parent branch behind origin too, and Drift-Await then finds the capture's head equal to HEAD.
  - It returns Stuck with `Reroute` set, which sends the run to Plan-Burler-Review, when the plan amendment record exists, and keeps `ahead_of` set until its Done on re-entry.
  - Re-entered with its settled mark set and the plan amendment record present, it routes to Plan-Burler-Review again.
  - It is Stuck, with a way forward, on gate findings with no amending entry.
  - Re-entered after D7 recorded its entries, it records none again, spawns no fixer and goes on to step 7.
- D5: one table-driven Tier1 test reaches each new Stuck of the rows and checks its way forward.
  The rows are the re-align cap, the unreadable snapshot, gate findings with no amending entry, a code-branch commit that blocks the merge, a refused re-capture and a fixer report that fails Go's check.
- D6: `runfsm.Judge` reads a run whose plan-ahead record holds a park mark as `Parked`. Tier0.
  - It reads a parked run with a cancel or pause intent as Cancelling or Paused, and a parked run as Parked, never Running.
  - `runfsm.Act` answers a parked run with a wait under the reason `parked`, and its refusal names its way forward.
  - With `Aside.Park` set, the parked run reads as not parked.
- D6: a `TestReadRun` row reads a parked run whose pair stands on another machine as `Parked`.
- D6: a `Parked` run takes no slot under `beam.max_runs`, gets no pass and no dead-driver notice. Tier0.
  - The dobby resumes a parked run for which Pending over its current `depends_on` lists none, before it starts a released task.
  - It never resumes one with a dependency still pending, one whose dependency was added to `depends_on` after Ahead-Check and has not landed, or one a pause covers.
- D6: Tier1.
  - A hand `lym batten run` on a parked run with a pending dependency is refused, naming its way forward.
  - A goto from a parked Dependency-Await to Plan-Write leaves the run judged Running with no park mark.
  - A goto from a Stuck Dependency-Await to Plan-Write after the merge marks the record merged and settled, and the next Dependency-Await is Done.
  - The hub start, beam start and hibernate-wake reopen paths leave a parked run's session closed.
- D6: Tier2.
  - The dobby ends a parked run's processes and reed session only after the park mark is committed, and a resume reopens the session.
  - A later pass's yield commits no second park mark.
  - A park mark written but not committed reads as running, and the next yield commits it.
  - A crash before the mark's commit leaves a run the dobby drives again, and a crash after it leaves a parked run whose session the next pass closes.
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
- D8: a dependency whose entry carries `ahead_of` does not count as planned, so a third link C stays held until B's mark clears. Tier0, in D1's table.
- D9: the board's At cell and meta line render `plans ahead of <slug>` for an entry with `ahead_of` whose status names a plan row. Tier0.
  - They render `parked ahead of <slug>` when the status names a `DependencyAwait` row.
  - Cancelling, discarding or landing the run clears `ahead_of`.
  - A board rewrite by another writer keeps `ahead_of`.
  - A replayed local `ahead_of` set survives a replay onto a moved origin.
- D10 Review: `internal/heddleengine/glossary.md` carries the parked-run line D10 gives.
