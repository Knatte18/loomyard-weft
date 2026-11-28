```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal and branch the cards add, I traced whether a real entry point can reach it.

**Findings**

1. MEDIUM — Card 3, `RefuseRemoval` origin read (FieldPairOrigin). The fail-closed state on an unreachable origin is reachable, but no rule guards it.
   - `runRule` does not return a read whose error is a transport failure. It records it in `Snapshot.ReadFailures` (`internal/fabricengine/executor.go:69-90,125-128`).
   - `gitexec.IsTransportFailure` is true for remote subcommands such as `ls-remote` (`internal/gitexec/transport.go:114-135`).
   - When nothing local remains, an unreachable origin reaches `RefuseRemoval` as an empty origin plus a ReadFailure. Unless the rule refuses on that ReadFailure, it reads "origin holds nothing" and answers `ErrPairNotFound`. Today `refuseWhenNothingRemains` returns the read error (`internal/fabricengine/remove.go:526-529`).
   - The card names no such branch and no row in `TestRefuseRemoval` for it.

2. MEDIUM — Card 2, `TeardownChild` origin reads (FieldArchiveTags, FieldTeardownOrigin, the task tip read). The same transport path reaches the child's reads.
   - Today these are hard stops:
     - `archiveWeftTip` returns an `ErrArchiveFailed` error on a failed `remoteHeadTip` (`archive.go:119-122`).
     - `pushLocalArchiveTags` fails on `remoteTagsUnder` (`archive.go:299-302`).
     - `deleteTaskBranchOnOrigin` turns a failed lookup into a kept reason with `failed=true` (`remove.go:594-597`).
   - The card says only that "a failed read is a transport read failure the rule decides on". It names no branch that ends the job before any delete, wraps `ErrArchiveFailed`, or sets taskFailed.
   - The plan deletes `TestArchiveWeftTip_UnreachableOriginErrors`. No `TestTeardownChild` row reaches an unreachable origin. `TestRemove_UnreachableOriginFailsClosed` is on no card, so it is left to catch the regression by accident.

3. MEDIUM — Cards 4 and 5, the busy-lock and lock-error branches placed in `CleanupOrphan` and `RemoteWarpDelete`. As written, the core cannot reach these branches.
   - The engine takes the try-lock: `holdTeardown` (`cleanup.go:237`) and `lockPairTeardown` (`cleanupremotewarp.go:152`). If it is taken through `runRule`'s lock, `runRule` returns the lock error straight away (`executor.go:117-121`), and the rule never sees it.
   - Neither card names a snapshot fact that carries the lock's answer to the rule. So the `TestCleanupSweep` and `TestRemoteWarpSweep` "busy lock" rows test a state that no real path produces.
   - The branches need either a named lock-outcome fact or to stay in the engine.

4. MEDIUM — Card 7, the archive-parent rows moved into `TestHandOverOwnedElsewhere`. The state those rows guard does not occur in that test.
   - The rows need a hand-over whose push carries a `Parent` pair, with the run's merge ahead of its upstream. `pairteardown/handover.go:258` takes `Parent` from `push.Parent`.
   - `TestHandOverOwnedElsewhere` builds no parent pair and no parent merge: a search for "Parent" and "merge" in its body finds nothing.
   - The card says the rows "take the takeover entry from the state that test already builds", but it lists no fixture step or helper that makes the parent merge. As written, neither row's assertion can be reached.

5. LOW — Card 2, the seam test's clash row ("a clashing local tag stops the job before any push"). The asserted order is wrong for a removal, and the state needs a hand-written job.
   - For a removal, the rule lists `ActionPush` of the local tip before `ActionTag`. Today's `archiveWeftTip` order is the same (`archive.go:129-150`), so a push already happened when the clash stops the job.
   - In a real flow, the parent's `tagWeftTipForArchive` makes that same tag first (`remove.go:240`, `cleanup.go:263`), so a local-tip clash refuses in the parent and never reaches the child.
   - The row reaches the child only through a hand-written job.

6. LOW — Card 6, the tracked-dirtiness read in `PruneFacts`. A failed probe has no stated meaning.
   - Today a probe that cannot run leaves the entry unprotected and the sweep goes on (`prune.go:221-224`).
   - Read as a snapshot field, a non-transport failure makes `runRule` return the error, so a failure would abort the whole prune (`executor.go:125-128`). The card does not say the reader folds the failure into "not dirty".

7. LOW — Card 5, `RemoteWarpDelete` runs "OwedTagPushes over the code store". The card does not say which job frames the call.
   - `OwedTagPushes` picks stores from the job's kind (card 2): the code store for a discard; the records store for a removal or cleanup, plus the code store when `DeleteTaskOnOrigin` is set.
   - Today's sweep pushes the code store's tags only, with no own tip (`cleanupremotewarp.go:172`). A removal-shaped job would also read the records store's tags, adding git processes, which D2 rules out.

**Reachable**
- Card 3: `TestRemove_RefusesATargetThatTurnedDirtyAfterTheSnapshot`. The hook runs after the lock and before the worktree removal's gate.
- Card 3: the kept-task-branch continuation, reached by an unlanded branch.
- Card 3: the sibling-remains error, reached by a locked sibling.
- Card 2: the owed-tag-before-delete row.
- Card 4: the live reread, through `SetCleanupAfterEnumerateForTest`.
- Card 9: the skip order.
- Card 1: the kept held-lock row.

**Calls made**
1. `grep` of `internal/pairteardown/handover.go`, the body of `TestHandOverOwnedElsewhere`, `gitexec.IsTransportFailure` and `TestRemove_UnreachableOriginFailsClosed`. My context did not show whether the hand-over test builds a parent merge, or which git errors class as transport failures.
