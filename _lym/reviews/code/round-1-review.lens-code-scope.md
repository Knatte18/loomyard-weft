```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced the diff's changes to the goal points of the decision record's board entry.

**Decisions.** The record has a `## Goal` and no `Added after Discussion` entries. Its other sections are empty.
- **G1**: have the row wait for the lock or retry the deferred push itself.
- **G2**: class the outcome as transient if it still cannot push.

**Changes and what they trace to**
- **C1**, the retry in the plan-ahead mark's setter: traces to G1. Evidence: `internal/loomcli/aheadwiring.go:17-21` (`aheadOfPushAttempts`, `aheadOfPushRetryWait`), `:34` (`aheadOfSetter` now calls `writeThroughDeferredPush`), `:38-51`. The setter is shared, so the Ahead-Check and Ahead-Await rows (aheadwiring.go:44, :100) get the retry too. It is the same seam and the same failure, so I count it as part of G1, not new scope.
- **C2**, `TestWriteThroughDeferredPush` and its file-header line: forced by C1. Evidence: `internal/loomcli/aheadwiring_test.go:58-60` and `:79-126` in the diff piece.
- **C3**, the new `TransientBoardPush` class (`board-push`): traces to G2. Evidence: `internal/shedengine/transient.go:32-34`.
- **C4**, the `ErrPushDeferred` case in `shedtransient.Class` and its doc bullet: traces to G2. Evidence: `internal/shedtransient/shedtransient.go:22-23`, `:54-55`.
- **C5**, the `doc.go` sentence and the `TestClassAndMark` row: forced by C4. Evidence: `internal/shedtransient/doc.go:15`, `internal/shedtransient/shedtransient_test.go:44`, `:52`.

**Decisions and what builds them**
- G1 is built by C1, with C2 as its test.
- G2 is built by C3 and C4, with C5 as docs and test.
- No decision is left unbuilt.

**Findings**

1. **LOW, class `scope`.** Location: `internal/shedtransient/shedtransient.go:54`.
   - **Summary:** the classification reaches past "the row". `shedtransient.Class` now tags every error that wraps `boardengine.ErrPushDeferred` as `board-push`, not only the plan-ahead mark's. That includes Finalize's done mark: `MarkTaskDone` → `SetStatusPushed` → `writePushed` → `pushOwnerCommit` → `afterOwnerPush`. That error goes through the shed's `Transient` classifier (`internal/shedbuild/newshed.go:96`). A Finalize stop that used to be a hard failure now becomes a `transient-stop` with an automatic loop re-step.
   - **Why it matters:** the goal asks for the Dependency-Await row's outcome to be classed transient. It does not license reclassifying other producers' deferred pushes. Neither the commit message nor the change description names this effect. The description's design decisions say only that other pushed writes "keep their present timing", which covers the retry and not the class.
   - **Evidence:** `internal/boardengine/ownerplan.go:255`, `internal/boardengine/board.go:379`, `:448`, `internal/loomcli/landingdeps.go:276-283`, `internal/landingshed/finalize.go:970-979`, `internal/shedbuild/newshed.go:96`.
   - **Fix:** either mark the class at the plan-ahead seam alone, or name the Finalize done-mark reach in the change description and in the `TransientBoardPush` doc comment as an intended effect.

I made no tool calls and created no throwaway repositories.
