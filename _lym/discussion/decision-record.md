## Goal

The dobby starts a jacquard task ahead of a dependency whose plan is approved, one parked run per chain

Takes: Every earlier part: the rows end to end, the parked state, the dobby's parked-run handling and the board's ahead_of. It builds D1 and D8 whole, and of D6 the bound on plan-ahead starts: no plan-ahead start while the dobby's counted runs, those whose entry carries ahead_of or whose Pending lists a dependency, number beam.max_runs or more, each admitted start counting before the next is weighed. It carries D6's tier1 criterion as the part that turns plan-ahead on end to end, writing the tier1 tests the earlier parts' code does not already pin.
Delivers: The plan-ahead readiness check in the dobby's start pass beside the pending check, telling the case by the recipe's rows, a Dependency-Await row and a run needing no Discussion, never the recipe's name; the counts-as-planned rule reading the dependency's recipe through block rows and following on_done from the on_done of the row carrying approve_seam: plan, never an on_stuck ring, refusing an entry with ahead_of; beam.plan_ahead, default true, through dobbyengine's per-task beam lookup (internal/dobbyengine/tasksetting.go); the dobby view's waiting list and heldStart's refusal branch reading the same condition; boardengine.Dependencies.Pending unchanged; the tests the criteria name.
Exports: beam.plan_ahead and the dobby's plan-ahead start.

## Scope

The part changes these packages:

- internal/dobbyengine (about 450 changed lines)
- internal/beamcli (about 80 changed lines)
- internal/shedbuild (about 100 changed lines)
- internal/battencli (about 250 changed lines)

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

### D8 — One parked run per chain

The planned-dependency rule in D1 refuses a dependency whose entry carries a plan-ahead mark.
B's mark clears only once B's Dependency-Await has merged and B's re-aligned plan is approved.
So C, which depends on B, may plan ahead only then, from a plan re-aligned against A's landed code.

Rationale: each link planned ahead of landed code adds error, and the mark is a board fact that every machine's dobby already reads.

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

- The check session's verdict quality decides how often plan-ahead pays off, and no figure for it exists yet.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - ahead-marked-writer-untested (class design, severity MEDIUM, open in rounds 1)
  - front-task-view-misses-plan-ahead-bound (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: dobby's start pass starts a jacquard task, and a tapestry task on a discussed entry, whose one dependency is a tapestry or jacquard task with status `running · Webster` and no plan-ahead mark. Tier0 table test.
  The same pass holds the task in each of these cases:
  - the dependency is a darn task, a project or a note;
  - the dependency's status is Plan-Write, Plan-Burler-Review or Plan-Burler-Fix;
  - the dependency carries a plan-ahead mark;
  - `beam.plan_ahead` is off;
  - the task's entry is undiscussed tapestry;
  - the dobby's runs whose entries carry `ahead_of` number `beam.max_runs`;
  - the dobby's plan-ahead starts that carry no `ahead_of` yet, its earlier ones or those the same pass admitted, fill `beam.max_runs` with its `ahead_of` runs.
  In every case `boardengine.Dependencies.Pending` still lists the unlanded dependency.
- D1: the dobby view shows a released B that the plan-ahead check admits as ready, not as held by its dependencies, and a refusal of its start is posted. Tier0.
- D8: a dependency whose entry carries `ahead_of` does not count as planned, so a third link C stays held until B's mark clears. Tier0, in D1's table.
- D6: Tier1.
  - A hand `lym batten run` on a parked run with a pending dependency is refused, naming its way forward.
  - The dobby's `--resume-parked` pass of a parked run with nothing pending reaches D5 step 3, and D3's merge at Ahead-Await.
  The same run without the flag is refused, naming its way forward.
  - A `--resume-parked` pass of a run the parent's dobby state does not name is refused, naming its way forward, and so is a hand `lym loom start` with the flag.
  - A goto from a parked Dependency-Await to Plan-Write moves the running run and leaves it judged Paused at Plan-Write with no park mark.
  - A goto from a parked Dependency-Await that the recipe's guard refuses leaves the run judged Parked with its park mark.
  - A goto of a parked run whose driver lock is held is refused as a goto of a running run.
  - A goto of a parked run to its own row clears the park mark and leaves it paused there, and the `lym loom resume` after it re-enters the row.
  - A D5 step 3 Stuck on a refused merge leaves the run judged Halted with no park mark, and `lym loom resume` re-enters the row.
  - A goto from a Stuck Dependency-Await to Plan-Write after the merge marks the record merged and settled, and the next Dependency-Await is Done.
  - The hub start, beam start and hibernate-wake reopen paths leave a parked run's session closed.
