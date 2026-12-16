```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input.

**Cases run:**
- **`leftoverKind`, a halted review with an open entry** (`haltedReviewRun`, State `blocked`, no in-flight pass): returns `LeftoverHaltedReview`. Correct.
- **`leftoverKind`, a halted review whose entry ended while batten still runs** (State `running`, EntryEnded): `drivable` is true, so the `LeftoverEnded` case is skipped and the halted-review case returns `LeftoverHaltedReview`. Correct.
- **`leftoverKind`, a halted review whose entry ended while batten is blocked:** the earlier case returns `LeftoverEnded`, so `reconcileEnded` removes the pair and `TaskStands` is never asked. That is existing behaviour for an ended entry. Correct as the change description says.
- **`leftoverKind` with Review false, Run Running, Covered, or a pass in flight:** returns "", false. Correct.
- **`dobbyRunViews`, an entry not on the board:** the zero `Task` has an empty `OriginBranch`, so Review is false. Correct.
- **`leftoverPairStays`, kinds Cancelled, HandedOver and Orphan:** returns "", nil, the same as the old code, which skipped the check for those kinds. Correct.
- **`haltedReviewPairStays`, `TaskStands` errors** (board read, origin read, `Heads()` or the `Head()` call): returns "", err. `tearDownLeftover` returns that error, the pair stays and the next try waits out the backoff. A failed read is not taken as "gone". Correct.
- **`haltedReviewPairStays`, branch on origin:** returns `haltedReviewPairStands`, which becomes a `PairKeptError`. Correct.
- **`haltedReviewPairStays`, branch gone and PR number 0:** returns "", nil and the teardown runs. Correct.
- **`haltedReviewPairStays`, branch gone and PR closed:** the same, "", nil. Correct.
- **`haltedReviewPairStays`, entry gone from the board between the view and the teardown:** `TaskStands` answers false, so the pair is torn down and the claim settle meets a missing entry. That is acceptable, since the entry ended.
- **`tearDownLeftover` → `Teardown.Run` with `Landed` true for a review pair:** `removalOf` makes the removal local with force and a snapshot. `settles` is computed from the original `req.Local` (false), so the board entry is marked done. That matches the Goal's "torn down locally as a landed review is". Correct.
- **`tearDownLeftover`, the `Teardown.Run` result:** the Result is dropped with `_`. For a halted review its `Warning` is not empty. See F1.
- **After the teardown, the next tick:** `runfsm.Derive` puts the batten record ahead of `BoardDone`, so the run never reads Landed. The pair is absent, so it is no leftover either. See F1.
- **`EndSession` while a resume races the teardown:** `QuietWait` is zero, so `waitQuiet` makes 0 attempts. With `RefuseWhenBusy` false, it warns and ends a driver that is not quiet. See F2.

**Findings:**

- **F1. MEDIUM, design.** `internal/beamcli/dobbydeps.go:795-803` (`tearDownLeftover`, `_, err = teardown.Run(...)`).
  A halted review's batten run record is left standing once its pair is removed, and the follow-up step that would clear it is thrown away.
  - `Teardown.Run` sets `Result.Warning` from `followUpOver` (`internal/pairteardown/teardown.go:644-648`).
  - For a run stopped at Run-Shed, `BattenFollowUp` gives "then run `lym batten cancel <slug> --remove` …" (`internal/pairteardown/followup.go:36-43`).
  - For a landed run the follow-up is empty, since it is past Land, so the dropped Result lost nothing until now.
  - Afterwards `runfsm.Derive` does not read the run as Landed, because the batten record outranks `BoardDone` (`internal/runfsm/state.go:76-80`). Halted falls to `AnswerAct` in `Act` (`internal/runfsm/act.go:115-145`).
  - The run therefore stays on the dobby's run list: neither done nor cancelled, with no pair and its entry done. Nothing clears it, and when batten's state is `running` it stays drivable (`internal/dobbyengine/passes.go:137`).
  - Fix: settle the record as part of the teardown, or at least log or report `Result.Warning` for this kind.
- **F2. LOW, design.** `internal/beamcli/dobbydeps.go:796-802`: a resume that races the teardown gets its driver ended.
  - The view's `DriverLockHeld` and in-flight checks are taken before `TaskStands` and `Teardown.Run`.
  - A `lym loom resume` started in that window gets its live driver ended: `Request.QuietWait` is zero, so `waitQuiet` makes no attempt, warns "ending a driver that is not quiet" and goes on (`internal/pairteardown/teardown.go:654-670`).
  - A landed pair had no resume path, but for a halted review a resume is the operator's documented alternative.
  - The impact is bounded: `TaskStands` has just read the subject as gone, so the resume would end the run anyway.
  - Fix: set `RefuseWhenBusy` for the `LeftoverHaltedReview` kind, so the teardown backs off instead.

I created no throwaway repositories.

Tool calls:
1. `followUpOver` and the `runfsm` state order: needed to know what state the run is left in after the teardown, which the manifest did not cover.
2. The Landed precedence over `BoardDone` in `runfsm/state.go`: to confirm a done entry does not end a run that still has a batten record.
3. A search for the act-rule entry points: to locate `Act`.
4. The `Act` and `Judge` bodies in `runfsm/act.go`: to see what verdict a halted run with no pair gets.
