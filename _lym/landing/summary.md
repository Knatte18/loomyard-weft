# Park a run on a pending dependency, then merge the parent

Jacquard gains two rows, both on a new `DependencyAwait` engine:
`Ahead-Await` right after `Ahead-Check`, and `Dependency-Await` between `Plan-Bouncer`'s Done and `Drift-Await`.
They let a run that waits on, or plans ahead of, an unlanded dependency hold until the dependency lands,
then take the landed code in before it goes on.

## What the rows do

- Each decides in its own call whether it has anything to do, so neither carries an entry gate.
  - With no plan-ahead record, or a settled one, both are Done at once.
  - `Dependency-Await` also clears the board entry's `ahead_of` when the record is settled.
  - `Ahead-Await` acts on a `wait` verdict alone and is Done at once on `ahead`.
  - `Dependency-Await` acts on any unsettled record.
- While a dependency in the board entry's current `depends_on` is pending, the row yields.
  Before its first such yield it writes a park mark naming the row into `_lym/loom/plan-ahead.json` and commits it,
  unless the committed record already holds it.
  A yield persists nothing of its own, so the committed mark is the fact that the run is parked.
- Once none is pending, the row:
  1. commits the mark's clear alone, so a later Stuck leaves a run with no park mark;
  2. merges the parent;
  3. commits the merged tip mark;
  4. sets the merge record's aligned tip to the merged tip;
  5. clears `ahead_of`;
  6. marks the record merged and settled, and is Done.

  A re-entry skips each step whose mark the record holds.
- `Plan-Bouncer`'s `on_done` is now `Dependency-Await`, which declares `on_reroute: Plan-Burler-Review`.

## The merge step

`landingshed.MergeParent` is Parent-Align's merge step alone, for a task holding no work of its own.
It runs neither the landing gate nor the merge fixer.
It fetches and takes the parent's upstream tip, never an owed local tip, so it moves no local parent ref.
A task head that is not an ancestor of that tip is refused, naming the commits by kind, each with its own way forward:

- commits the local parent lacks are the task branch's own: move them to another branch;
- an owed landing the task forked from, with a failed push record: that record's way forward;
- any other commit the local parent holds and its upstream lacks: push it or move it off the parent.

Otherwise the head fast-forwards to the tip and the merge record is written.

## The branch point rule

A drift capture is admitted only with HEAD at the branch point.
After this merge, the merge base with the local parent can lag HEAD.
`landingshed.BranchPoint` is now the one rule for the branch point:
the merge record's merged tip when one exists, and otherwise the merge base with the local parent.
`pairMergeBase` in `internal/loomcli` and the drift verbs' `gitFacts` in `internal/driftcli` both read it.
`taskMergeBase` keeps its own fallback to the raw merge base.

## Other changes

- A goto to `Ahead-Check` is refused once the code branch holds a commit its branch point lacks.
  The way forward is a goto to `Plan-Write` or a later row.
- Ahead-Check rewrites the plan-ahead record (`last_yield`) on each yield on an unapproved snapshot plan.
  Run-Shed gains `InnerRunDeps.ChildProgress`, and batten wires it to that record.
  A write after the last respawn resets the respawn count, as a status write does.
  So a driverless run waiting out `tapestry.plan_ahead.snapshot_wait_min` is re-called past `respawnCap` until its verdict.
- `PlanAheadRecord.Parked` is now the row name, not a boolean; nothing wrote it before.
  `ParsePlanAhead` reads the committed bytes.

## Design decisions

- One producer serves both rows, told its phase (`before-plan` or `after-plan`) by a recipe config key.
  The re-align steps that follow the merge can then extend the after-plan phase alone.
- Until those re-align steps land, `Dependency-Await` ends right after the merge, as `Ahead-Await` does.
  Its `on_reroute` edge is declared but never taken yet.
  Step 1's branch for a settled record with a plan amendment record also comes with that routing.
- The row orders its last writes so that a crash leaves a settled record only after `ahead_of` is cleared.
  The order is: aligned tip, then `ahead_of`, then the settle.
- The Ahead-Check goto guard judges own commits against the branch point, not the local parent.
  After the merge the task holds upstream commits the local parent may lack.

## Not covered here

- The `Parked` run state, the goto admission of a parked running run, the dobby's resume pass and slot rules.
- Steps 4 to 8 of the re-align: re-capture, plan gate, re-align fixer and reroute.
- No test runs the detached `lym drift capture-child`.
  Its `gitFacts` reads the same `landingshed.BranchPoint`, which a unit test pins.
  The in-process admission is driven over a forged hub.

## Merge danger

**Door:** one-way
**Blast radius:** loom
