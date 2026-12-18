```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Decisions** (the record's `## Decisions` is empty and it has no `Added after Discussion` entries, so these are the board entry's Goal/Idea points):
- **G1**: abandoning a run must finish in seconds, whatever row it stands at.
- **G2**: a paused run counts as quiet for `fabric remove`.
- **G3**: a run whose agent is idle at a question counts as quiet for `fabric remove`.
- **G4**: `batten cancel` ends the run's processes itself.
- **G5**: `batten cancel` leaves the remote teardown to the background, without waiting on it.

**Changes → decision**
- **C1**: `awaitRunLockOrPass` judges the holder on the first probe, split out as `judgeRunLockHolder`. Files: `internal/pairteardown/skip.go` and its header, plus the matching parts of `doc.go` and `awaitrunlock_integration_test.go`. Traces to G2, and G1 for paused runs.
  - It also changes how `lym reed down` waits, because `EndBeforeSessionDown` shares the function. That change is forced by C1, not unrequested scope.
- **C2**: the removal carries the task-branch discard into the teardown child. Files:
  - `Request.DiscardTaskBranch` in `teardown.go`
  - `removeThrough` routing and the interface in `removal.go`
  - `RemoveDiscardingTaskBranch` and `removePair`'s `discardTask` in `remove.go`
  - `RemoveFacts.DiscardTask` and `RemovalJob` in `fabriccore/removal.go`
  - `TeardownJob.DiscardTask`, `TaskDiscardError` and `FailedTeardownSteps` in `teardownjob.go`
  - `runRemoteTeardown`, `discardTaskBranchHeld`, `failure()` and `teardownFailures` in `remoteteardown.go`
  - the `discardUnderHold` split in `taskbranchdiscard.go`
  - the early return on `RemoteHandedOff` in `cancel.go`

  Traces to G5, and G1 for cancel.
- **C3**: tests and docs for C2: the new row and the changed assertion in `cancel_test.go`, the table in `removethrough_test.go`, the cancel paragraph in `pairteardown/doc.go`, and the order paragraph in `battencli/cli.go`. Forced by C2.

No change lacks a decision, so there is no unrequested scope.

**Decision → changes**
- **G1**: C1 for paused runs and C2 for cancel. Only partly built: an unpaused run idle at a question still waits out the quiet bound (see G3).
- **G2**: C1.
- **G3**: no change builds it. The change description says it is left for a separate change.
- **G4**: no change in this diff. Cancel already ends the run's processes before the removal: `EndForCancel` comes before `RemovePair` in the existing `wantCalls` (`cancel_test.go`) and the cancel order in the `cli.go` doc. It was already met at the base, so no finding.
- **G5**: C2.

**Findings**
1. **BLOCKING · scope**
   - **Where:** `internal/pairteardown/skip.go`, `driverChecksSkipped` and the quiet wait.
   - **What:** the goal point that a run whose agent is idle at a question counts as quiet for `fabric remove` is not built. An unpaused run whose agent waits at a question still waits out the quiet bound and is then refused, so G1's "finish in seconds whatever row it stands at" fails for that row too.
   - **Evidence:**
     - Board entry, `## Idea`: "a paused run, or one whose agent is idle at a question, counts as quiet for `fabric remove`".
     - `_lym/landing/summary.md`, Design decisions: "An unpaused run whose agent sits idle at a question is not yet read as quiet. `fabric remove` still waits its quiet bound, then refuses with the way forward to pause the run."
     - `skip.go`, `driverChecksSkipped`: skips only on an ended or owned-elsewhere verdict, a pause, a done board entry, or landed with no batten. Nothing in the diff touches it.
   - **Fix:** read an idle-at-question agent as quiet in `fabric remove`'s quiet check, using the same pane reading `lym tender pause` uses for `already_idle`. Or, if the parent accepts the deferral, the parent rules the drop with `lym loom decision rule`; that call is outside the fixer's reach.

Tool calls: none. Everything I needed was already in the inherited context. I created no throwaway repositories.
