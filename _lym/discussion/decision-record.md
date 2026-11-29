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
The dobby view's waiting list shows an entry with a run status as running, never as waiting on its pending dependencies.

Bound: the status read is the dependency's latest transition.
A dependency sent back past its plan approval after B's Ahead-Check does not stop B.
B plans from the snapshot D2 took, and D5's re-align meets whatever A lands.

Rationale: the operator ruled one list with one meaning.
The board status is a fact that every machine's dobby reads, and the recipe's main line turns it into "past plan approval".

### D2 — Ahead-Check decides up front whether B plans ahead

`Ahead-Check` is a new row between Record-Seed and Drift-Baseline.

- When every dependency has landed, it writes no plan-ahead record and is Done at once.
- A dependency that no longer counts as planned under D1 gives the verdict `wait`, with no check session, and B parks at Ahead-Await (D3).
  This is the case where the dependency was sent back past approval between B's start and this row.
- For each other unlanded dependency, the row snapshots that dependency's decision record and plan into B's `_lym/loom/ahead/<slug>/`.
  It reads them through fabric from the dependency's records branch: the local tip when the dependency's pair stands on this machine, otherwise origin's.
- A snapshot whose plan overview lacks `approved: true` (`planparser.SetApproved`'s flag), while the dependency still counts as planned, means its push is owed.
  The row yields, and the driver re-calls it as it re-calls any yielding row.
- It spawns one check session, with its model at `tapestry.plan_ahead.check_model`.
  The session reads B's decision record and every snapshot.
  It estimates how much of what B builds on each dependency that dependency's change will reshape: parts its record leaves open or names as risks, and cards likely to move.
  It writes a verdict of `ahead` or `wait`, with a reason per dependency.
- Go writes the plan-ahead record at `_lym/loom/plan-ahead.yaml`.
  The record holds the dependencies, each snapshot's source tip, the verdict and its reasons, and later the park and merged marks (D5, D6).
  It is read and written only through its one parser in `internal/loomshed`, tolerant of unknown keys and rewritten through `internal/state`.
- Go writes B's plan-ahead mark (D9) for those dependencies.

Bound: the verdict is taken once, before any plan is written.
A goto back to Ahead-Check takes a fresh snapshot and a fresh verdict and rewrites the mark.
No later row reopens the verdict.

Rationale: the operator put the choice up front, so that no plan is written ahead and then thrown away.
The estimate is a reading of documents, so it needs an agent.

### D3 — A wait verdict parks B before it plans

`Ahead-Await` is a new row right after Ahead-Check, on the `DependencyAwait` engine D5 defines.

- When the plan-ahead record is absent, its verdict is `ahead`, or it is marked merged, the row is Done at once.
  It decides this in its own call, as a row whose off reads more than a config key does.
- On `wait`, B parks (D6) until no recorded dependency is pending.
- B then merges its parent as D5's merge step does, marks the plan-ahead record merged, clears its plan-ahead mark, and goes on to Drift-Baseline and Plan-Write.
  No re-align fixer runs, because no plan exists yet.

Bound: B then plans from the landed code, as it would have after a later start.
Its merge record names the merged tip, so later rows read that tip and not B's fork point.

Rationale: B has already started by the time Ahead-Check runs.
Parking it holds no run place and no window, which matches waiting as today, and it keeps one park mechanism for both rows.

### D4 — B's Plan rows read the snapshots as design context

- Plan-Write's table in `internal/loomengine/plan.go` and its stencil `contracts/stencils/loom/loom-template-plan.md` gain the snapshot directories as inputs.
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

1. With no plan-ahead record, or one marked merged, the row clears B's plan-ahead mark when it is still set and is Done.
2. While a recorded dependency is pending, B parks (D6).
3. Once none is pending, it clears the park mark and catches the parent up from origin through fabric, so a landing made on another machine is present.
   It then merges B's parent into B with Parent-Align's merge code in `internal/landingshed`, under its own row name.
   So its fixer attempts and failure record are its own, and it never spends Parent-Align's.
   It writes the merge record that Parent-Align and Drift-Verify read.
4. When `drift.enabled` is on, it re-captures the drift baseline on the merged tree through driftengine's main capture.
   That capture moves the old baseline to a backup, and Drift-Await waits for the new one.
   B holds no code change yet, so the baseline it captures is the parent tip it now builds on.
5. It runs the plan gate over the merged tree.
   The record is not yet marked merged, so the exemption is off for this run only, and the gate's findings are kept as fixer input.
6. It runs the re-align fixer (D7).
7. It marks the plan-ahead record merged and sets the merge record's aligned tip to the merged tip.
   A later Parent-Align and Drift-Verify then judge only what landed after it.
8. It then goes one of three ways:
   - When D7 recorded an entry that amends the plan, the row routes the run to the recipe's `amendment_target`, Plan-Burler-Review.
     The Plan-Review ring carries the amendment and fixes the cards the step 5 findings named, and Plan-Bouncer approves again.
     Its Done enters Dependency-Await, where step 1 clears the mark.
   - When the gate was clean and D7 recorded no amending entry, the row clears B's plan-ahead mark and is Done.
   - When the gate had findings and D7 recorded no amending entry, the row is Stuck for the parent.
     Its way forward is a goto to Plan-Burler-Review, or to Plan-Write.

Bound: the merge brings in everything else that has landed on the parent, as Parent-Align already does later today.
A chain run in a beam of its own keeps that small.
The plan-ahead mark stays set until the re-aligned plan is approved, so no dependent C snapshots B's plan before then (D8).

Rationale: this follows the operator's steps 4 to 6.
It reuses the existing merge, amendment and drift-capture machinery, so the later Parent-Align and Drift-Verify read one consistent history.

### D6 — A parked run holds no run place, session or window

The park mark:

- Before a `DependencyAwait` row yields on a pending dependency, it writes a park mark naming the row into the plan-ahead record and commits it.
  A yield persists nothing in shed, so the park mark is the persisted fact.
- `pairteardown.ReadRun` reads the park mark.
- `internal/runfsm` gains the state `Parked`, which takes precedence over running.
  Every reader takes it from `runfsm.Judge` (PATTERN-run-fsm).

How the dobby treats a parked run:

- A run judged `Parked` takes no slot under `beam.max_runs`.
  Its run view sets `NoSlot`, as an unheld pawl run's does today.
- The dobby ends its processes through `internal/runproc`, its reed session through reed, and its Konsole window.
- The dobby's pass planning and its run notices skip it.
  So it is never re-driven, and it is never reported as a dead driver.
- The hub start, beam start and hibernate-wake reopen paths leave it closed.
- Its pair stays on disk, local, and is never torn down or handed to origin.

How it resumes:

- On each pass the dobby resumes every parked run for which `boardengine.Dependencies.Pending` lists none of the recorded dependencies.
  It skips one that a pause or hold covers, as `PauseCovers` does for starts.
- It does so before it starts any new task, under the same `beam.max_runs` count.
- It reopens the run's session and window as a start does and drives the run on.
  The row then finds no dependency pending and goes on at D5's step 3.
- A parked run that finds no free slot is first in line for the next one.

Bound: only the owner machine's dobby resumes a parked run.
A dependency that leaves the board counts as met, as Pending counts it, and D7's cap catches the large re-align that follows.
A dependency that never lands keeps B parked: nothing times out, and the parent can still move the run by goto or cancel.
The number of parked runs is bounded only by the dependents released, since each one took a run place when it started.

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
Each entry names the cards it changes, and every gate finding is covered by some entry.
It edits neither the record body nor a card.

Go then counts the cards the proposed entries name, counting an entry that names no card as one.
At or under `tapestry.plan_ahead.realign_cap`, Go records each entry through `lym loom decision add`'s writer, with the amends-plan flag on every entry that names a card.
Over the cap, Go records nothing and the row is Stuck for the parent.
The way forward is to record the calls by hand, or to send B back to Plan-Write by goto.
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
- B's run writes it through the same batten status-write path its transitions use.
  Ahead-Check sets it, and D3's or D5's clear step clears it.
- Every path that clears an entry's run status clears it too: cancel, discard and landing.
- Every board writer carries the field through a rewrite.
- The board renders it beside the status, in the At cell and in the design-doc meta line, slugs comma-joined.
  It reads `parked ahead of <slug>` while the status names a `DependencyAwait` row, and `plans ahead of <slug>` otherwise.
- The field is a run fact like the status, never a change to the entry's body or scope.

Rationale: the operator asked for the mark, and D8's chain bound reads the same field.

### D10 — The glossary gains the parked run

`internal/heddleengine/glossary.md` gains this line:
`- **parked run**: a run held at a dependency wait row until its dependencies land, holding no run place, session or window. Never: sleeping run, suspended run.`

Rationale: the parked run is a new lym term that the board, records and agents will use.

## Constraints

- PATTERN-shed-recipe-registry:
  - the three rows run on producers registered in the one `shedrecipe` map;
  - Ahead-Await and Dependency-Await decide their off in their own call, because it reads a record;
  - dobby tells the plan-ahead case by the recipe's rows, never its name.
- PATTERN-run-fsm: `Parked` is a `runfsm` state derived from the inputs `pairteardown.ReadRun` reads.
- PATTERN-fabric-boundary and PATTERN-gitrepo-client-boundary: the snapshot read, the parent catch-up and the merge run through fabric.
- PATTERN-config-layers and PATTERN-config-key-names:
  - `beam.plan_ahead` is a per-task beam setting read through dobbyengine's one lookup;
  - `tapestry.plan_ahead.check_model` and `tapestry.plan_ahead.realign_cap` are loom row settings read through the row's setting lookup;
  - every message names a key in full through configengine's key-name helper.
- PATTERN-tolerant-records and PATTERN-sole-parsers: the plan-ahead record and the re-align report each have one parser, refuse no unknown key, and are rewritten through `internal/state`.
- PATTERN-stencil-ownership: the check session's prompt and the fixer mode's wording are stencils read through `stencilstore`.
- PATTERN-refusal-way-forward: each new Stuck names its way forward, and a test reaches it.
  They are the re-align cap, an unreadable snapshot, and gate findings with no amending entry.
- Fact (`internal/shedengine/doc.go`): a Yield persists nothing and leaves the run at its row, still running.
  So D6's park mark is the persisted fact.
- Fact (`internal/dobbyengine/passes.go`): a paused or halted run takes a slot today.
  The run view's `NoSlot`, `OwnedElsewhere` and `EntryEnded` are the exemptions.
- Fact (`internal/boardengine/dependency.go`): Pending counts a slug absent from the board as met.
- Fact (`internal/driftengine/doc.go`): a main capture moves a non-empty baseline to a numbered backup and never overwrites it.

## Auto-mode assumptions

- D1: `beam.plan_ahead` defaults to on, and a discussed tapestry entry counts like a jacquard task.
- D2: the up-front estimate is an agent's verdict.
- D3: a `wait` verdict parks B at Ahead-Await rather than returning it to the ready queue.
- D7: the re-align goes through Go-recorded decision entries and the Plan-Review ring.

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
  - the task's entry is undiscussed tapestry.
  In every case `boardengine.Dependencies.Pending` still lists the unlanded dependency.
- D2: Ahead-Check writes no plan-ahead record when every dependency has landed. Tier1, over a hubforge hub, with the check session's verdict file given.
  - With an unlanded dependency it snapshots that dependency's record and plan, and writes the record and B's `ahead_of`.
  - It yields when the snapshot's plan is not approved while the dependency's status is past approval.
  - It writes `wait` with no session when the dependency's status is back at Plan-Write.
- D2: the plan-ahead record round-trips an unknown key. Tier0.
- D3: on a `wait` verdict Ahead-Await parks. After the dependency lands it merges the parent, marks the record merged, clears `ahead_of` and is Done without spawning a fixer. Tier1.
  On `ahead` or no record it is Done at once, and a later Dependency-Await on the merged record is Done without merging again.
- D4: B's plan gate passes a card that edits a glyph a snapshot plan creates while the record is not marked merged. Tier1.
  It reports `path-missing` for the same card once the record is marked merged and the merged tree lacks the symbol, and passes it when the tree has it.
- D4 Review: `contracts/stencils/loom/loom-template-plan.md` names the snapshot directories as design context, never scope.
  It also tells the writer to cite a dependency's created symbol by its plain glyph.
- D5: Dependency-Await parks while a recorded dependency is pending. Tier1.
  - Once none is pending, it merges the parent from origin's tip and writes the merge record with the merged tip as aligned tip.
  - It keeps its fixer attempts apart from Parent-Align's.
  - It re-captures the baseline when `drift.enabled` is on.
  - It routes to Plan-Burler-Review when an amending entry was recorded, and keeps `ahead_of` set until its Done on re-entry.
  - It is Stuck, with a way forward, on gate findings with no amending entry.
- D6: `runfsm.Judge` reads a run whose plan-ahead record holds a park mark as `Parked`, ahead of running. Tier0.
- D6: a `Parked` run takes no slot under `beam.max_runs`, gets no pass and no dead-driver notice. Tier0.
  - The dobby resumes a parked run whose recorded dependencies Pending no longer lists, before it starts a released task.
  - It never resumes one with a dependency still pending or one a pause covers.
- D6: the dobby ends a parked run's processes and reed session, and a resume reopens the session. Tier2.
- D7: a re-align report whose entries name more cards than `tapestry.plan_ahead.realign_cap` ends the row Stuck with no entry recorded, naming the way forward. Tier1.
  Under the cap, each entry is recorded, with the amends-plan flag where it names a card.
- D7 Review: the `ahead-align` fixer stencil tells the fixer to propose entries in its report, naming the cards each changes and covering every gate finding.
  It also tells the fixer to edit no card or record body.
- D8: a dependency whose entry carries `ahead_of` does not count as planned, so a third link C stays held until B's mark clears. Tier0, in D1's table.
- D9: the board's At cell and meta line render `plans ahead of <slug>` for an entry with `ahead_of` whose status names a plan row. Tier0.
  They render `parked ahead of <slug>` when the status names a `DependencyAwait` row, and cancelling or discarding the run clears `ahead_of`.
- D10 Review: `internal/heddleengine/glossary.md` carries the parked-run line D10 gives.
