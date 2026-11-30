# loom: park on pending dependencies, then merge the parent

A run with unlanded dependencies could get an Ahead-Check verdict, but no row acted on it.
This adds two jacquard rows on one new `DependencyAwait` engine, which park the run and later bring the landed code into it:

- `Ahead-Await`, between `Ahead-Check` and `Drift-Baseline`, acts on a `wait` verdict, before any plan is written.
- `Dependency-Await`, between `Plan-Bouncer` and `Drift-Await`, acts on a run that planned ahead, once its plan is approved.

While a dependency in the board entry's current `depends_on` is pending, the row yields.
Once none is, it merges the parent's upstream tip into the code branch, writes the merge record,
sets its aligned tip to the merged tip, clears `ahead_of` and marks the plan-ahead record merged and settled.

A plan written ahead is **not** yet re-aligned onto the landed dependencies:
`Dependency-Await` goes straight on to `Drift-Await` after the merge.
It declares `on_reroute: Plan-Burler-Review`, but nothing takes that edge yet.

## Design decisions

- **Park mark.** A yield persists nothing, so before its first yield the row writes `parked: <row name>`
  into `_lym/loom/plan-ahead.json` and commits it.
  The mark is cleared in a commit of its own before the merge.
  `PlanAheadRecord.Parked` changes from a bool to that string.
- **Merge step.** `landingshed.MergeParent` is Parent-Align's merge step alone, with no landing gate and no merge fixer.
  It takes the upstream tip, never an owed local one.
  It refuses a dirty worktree, and a code HEAD that is not an ancestor of the tip.
  The latter refusal sorts the extra commits into the task's own, an owed landing and other local-parent commits,
  each with its way forward.
- **Branch point.** The drift capture's branch point (`landingshed.BranchPoint`, used by `internal/loomcli`
  and `internal/driftcli`) is the merge record's merged tip when there is one,
  otherwise the merge base with the local parent.
  The merge moves no local parent ref, so the merge base alone could lag HEAD.
- **Lost merge record.** The merged-tip mark is committed and the merge record is not.
  When the record is missing or unreadable at the aligned-tip step, a minimal one is written.
- **Goto guard.** A goto to `Ahead-Check` is refused once the code branch holds a commit of its own.
  The way forward is a goto to `Plan-Write` or a later row.
- **Respawn cap.** A run waiting on an unapproved snapshot plan now rewrites the plan-ahead record
  (new `last_yield` key) on each yield.
  Batten's `Run-Shed` and the dobby's driver-dead notice count a write to that record as progress, like a status write,
  so the snapshot wait can run out past the respawn cap.

## Tests

- `internal/loomcli/aheadawait_integration_test.go`: park, merge with the local parent behind origin, settle,
  a later `Dependency-Await` merging nothing, the merge refusals and the goto guard.
- `TestCapture_AfterTheParentMerge` in `internal/driftcli`: the detached capture after the parent merge.
- `TestInnerRun_RespawnCapPassedUntilAheadCheckGivesItsWaitVerdict` in `internal/battenshed`:
  the `wait` verdict is reached past the respawn cap.

## To check

- **A parked run and the respawn cap.** A park yield writes nothing after the first, so it is not progress.
  By the `Run-Shed` code, a driverless parked run stops being respawned after the cap.
  Once its dependency lands, it then needs a hand `lym loom start` in the task worktree;
  `lym loom resume` starts no driver for a running run.
  Parking also adds no run state of its own and no slot exemption.
- **No live run by hand.** Parking on a real dependency, landing it and watching the run merge and capture
  has not been done on a live hub.

## Merge danger

**Door:** one-way
**Blast radius:** loom
