## Goal

The dobby frees a parked run's slot, session and window, and resumes it before new starts

Takes: parked-run-state's runfsm.Parked, Aside.Park and --resume-parked flag. Of D6 it builds How the dobby treats a parked run and How it resumes, whole: no slot under beam.max_runs while Pending over the current depends_on lists a dependency, the run view setting NoSlot; a slot and no second resume while its resume pass is in flight in the dobby's own record or its driver lock is held; ending its processes through internal/runproc, its reed session and its Konsole window only while Pending lists a dependency and only after reading the committed park mark through runfsm.Judge; pass planning and run notices skipping it but for the resume cap's notice; the hub start, beam start and hibernate-wake reopen paths leaving it closed; its pair staying local; resuming a parked run with nothing pending, no resume pass in flight and no driver lock held, skipping one a pause or hold covers as PauseCovers does, before any new start and under the same beam.max_runs count, each resume taking a slot before the next is weighed; reopening its session and window as a start does and spawning its pass with --resume-parked through spawnPass (internal/beamcli/dobbydeps.go); counting resumes per run in the dobby state record, reset once the mark reads cleared or a dependency pending, and after respawnCap resumes with the mark still committed resuming no more and posting the dead-driver notice naming the cap, with the goto-to-own-row then resume way forward. It builds D10 whole.
Delivers: The dobby's parked-run handling and resume pass with the tier0 and tier2 tests the criteria name; the glossary line D10 gives in internal/heddleengine/glossary.md.
Exports: Nothing new beyond the dobby's behaviour; plan-ahead-start counts against the same slots.

## Scope

The part changes these packages:

- internal/dobbyengine (about 800 changed lines)
- internal/beamcli (about 200 changed lines)
- internal/battencli (about 60 changed lines)
- internal/machinecli (about 30 changed lines)
- internal/hibernateengine (about 30 changed lines)
- internal/heddleengine (about 2 changed lines)

## Decisions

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
- A parked run's shed state is running, and `shedengine.Goto` refuses a running run before any guard runs (`internal/shedengine/goto.go`).
  So the goto request gains an admission, told by the recipe owner as its Guard is.
  Under the run lock, it lets `shedengine.Goto` move a running run whose committed plan-ahead record holds a park mark and whose driver lock and batten run lock are both free,
  so a resume pass and its driver are never moved under them;
  every other running run is refused as today.
  The move leaves the shed state paused, as every goto does.
- The dobby's resume pass is the `lym batten run <slug>` child `spawnPass` starts (`internal/beamcli/dobbydeps.go`), with a new hidden flag `--resume-parked`.
  It sits beside the hidden `--continue-pass` and `--no-reopen` (`internal/battencli/cli.go`).
  The flag sets `Park` aside in batten's own act check, beside `runAside`'s `ShedPause` (`internal/battencli/arm.go`).
  Batten passes it on to the inner `lym loom start` its `childStartArgs` builds (`internal/battencli/wire.go`), as a hidden flag of that verb.
  There it sets `Park` aside in `refuseRestart`'s act check, beside `hubRunVerdict`'s `ShedPause` (`internal/loomcli/ownercheck.go`).
- The flag sets aside `Parked` alone.
  Batten and the inner `lym loom start` each admit it only when the parent's dobby state names the run as one it drives, read through `dobbyengine.ReadState` as `--continue-pass`'s check reads it.
  Otherwise the verb refuses, naming that the flag is the dobby's own and the way forward D6's refusal gives.
  A row that still finds a dependency pending yields and parks again.
- `lym batten run` without the flag and `lym loom resume` do not set `Park` aside, so a hand run of a parked run is refused with that way forward.
- Every reader takes the state from `runfsm.Judge` (PATTERN-run-fsm).

The park mark is cleared on these paths and no other:

- D3's merge and D5's step 3, once no dependency is pending;
- a goto of a run whose record holds a park mark, which clears it only once the move is written, in the `GotoAdmitted` hook of `shedverbs.Spec`, so a refused goto leaves the run parked;
  the hook is told only the target, so it keys on the mark the record holds, never on the row the goto leaves;
  a goto to Plan-Write while the record holds a merged tip and is not settled also marks the record merged and settled in that hook, since the new plan is written against the merged tree;
  unlike the hook's existing retire step, which only logs a failure, a clear that fails fails the goto after the move, since a run left paused with its mark reads `Parked` once resumed;
  its way forward is the same goto again, which finds the run paused, moves it and clears the mark;
- a cancel and a discard, which clear `ahead_of` with it (D9);
- Ahead-Check's entry, which removes the old plan-ahead record whole (D2).

How the dobby treats a parked run:

- A run judged `Parked` takes no slot under `beam.max_runs` while `boardengine.Dependencies.Pending`, over its current `depends_on`, lists a dependency.
  Its run view sets `NoSlot`, as an unheld pawl run's does today.
- A run judged `Parked` with nothing pending is resuming from the resume pass's spawn to the committed clear of the park mark at D3's merge or D5 step 3.
  Every tick in that interval reads the committed mark as `Parked`, since the dobby's run view judges with an empty aside (`internal/battencli/dobbyreads.go`).
  While its resume pass is in flight in the dobby's own record of the passes it spawned, or its driver lock is held,
  the run takes a slot under `beam.max_runs` and gets no second resume.
- Only while Pending lists a dependency, and only after it reads the committed park mark through `runfsm.Judge`,
  the dobby ends the run's processes through `internal/runproc`, its reed session through reed, and its Konsole window.
  A crash before the mark's commit leaves a running run that the dobby drives again.
  A crash after it leaves a parked run whose session the dobby closes on its next pass, or resumes once nothing is pending.
- The dobby's pass planning, outside the resume, and its run notices, but for the resume cap's notice below, skip it.
  So it is never re-driven, and it is never reported as a dead driver.
- The hub start, beam start and hibernate-wake reopen paths leave it closed.
- Its pair stays on disk, local, and is never torn down or handed to origin.

How it resumes:

- On each pass the dobby resumes a parked run for which `boardengine.Dependencies.Pending`, over B's current `depends_on`, lists none,
  and whose resume pass is not in flight and whose driver lock is not held.
  A dependency added to `depends_on` after Ahead-Check is waited on like any other, with no snapshot.
  It skips a run that a pause or hold covers, as `PauseCovers` does for starts.
- It does so before it starts any new task, under the same `beam.max_runs` count.
  Each resume it makes takes a slot before it weighs the next, so with more parked runs ready than free slots it resumes only as many as are free.
- It reopens the run's session and window as a start does and spawns the run's pass with `--resume-parked`, which sets `Parked` aside.
- Batten passes the flag to its Run-Shed row, which then spawns the inner `lym loom start` whatever its respawn count says, and resets that count.
  Without the flag, Run-Shed spawns `lym loom start` for a driverless running child only while its respawn count is below `respawnCap`,
  and the count resets only on a write of the child's status file (`internal/battenshed/innerrun.go`).
  A yield or a park writes no status file, so a run resumed after several parks would otherwise get no `lym loom start`.
- The dobby bounds the resumes in their place: it counts its resumes of each parked run in its state record,
  and the count resets once it reads the park mark cleared or a dependency pending.
  After `respawnCap` resumes with the mark still committed, it resumes the run no more and posts the dead-driver notice, naming the cap.
  The notice's way forward is `lym loom goto` to the run's own row in the task worktree, which clears the park mark and leaves the run paused, then `lym loom resume`.
  The row then finds no dependency pending and goes on: at D3's merge for Ahead-Await, and at D5's step 3 for Dependency-Await.
  A crash before that step clears the mark leaves the run parked with nothing pending, so the next pass resumes it again.
- A parked run that finds no free slot is first in line for the next one.

Bound: only the owner machine's dobby resumes a parked run.
A dependency that leaves the board counts as met, as Pending counts it, and D7's cap catches the large re-align that follows.
A dependency that never lands keeps B parked: nothing times out, and the parent can still move the run by goto or cancel, each of which clears the park mark.
The dobby makes no plan-ahead start (D1) while its counted runs number `beam.max_runs` or more.
It counts each of its runs whose entry carries `ahead_of`, or whose entry's `boardengine.Dependencies.Pending` lists a dependency.
The second case covers a plan-ahead start that has not reached Ahead-Check's verdict.
It also counts a run whose `depends_on` gained an unlanded slug mid-run, which only holds starts back.
Each plan-ahead start a pass admits counts before the pass weighs the next.
The dobby holds such a B on its pending dependencies as today.
A run planning ahead that parks keeps its `ahead_of`, so parked runs, each with its pair and baseline on disk, never outnumber the run places.

Rationale: these are the operator's rules for a parked run.
B was released when it began planning, so it never rejoins the back of the ready queue.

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
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - orch-hub-cap-and-paused-parked-corrections-unbuilt (class decision, severity MEDIUM, open in rounds 1, 2)
  - resume-session-reopen-untested (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D6: a `Parked` run with a dependency pending takes no slot under `beam.max_runs`, gets no pass and no dead-driver notice. Tier0.
  - The dobby resumes a parked run for which Pending over its current `depends_on` lists none, before it starts a released task.
  - It never resumes one with a dependency still pending, one whose dependency was added to `depends_on` after Ahead-Check and has not landed, or one a pause covers.
  - A tick between a resume pass's spawn and the committed clear of the park mark, with nothing pending, ends no process, session or window, counts the run under `beam.max_runs` and resumes it no second time.
  - With more parked runs ready to resume than free slots, it resumes only as many as are free.
  - After `respawnCap` resumes with the park mark still committed, it resumes the run no more and posts the dead-driver notice naming the cap and its way forward.
- D6: Tier2.
  - The dobby ends a parked run's processes and reed session only after the park mark is committed, and a resume reopens the session.
  - A later pass's yield commits no second park mark.
  - A park mark written but not committed reads as running, and the next yield commits it.
  - A crash before the mark's commit leaves a run the dobby drives again, and a crash after it leaves a parked run whose session the next pass closes while a dependency is pending.
- D10 Review: `internal/heddleengine/glossary.md` carries the parked-run line D10 gives.
