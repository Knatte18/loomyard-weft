```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the amended board entry.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the goal points under `## Goal`:
- **G1** (Case 1): a parent dobby leaves a nested beam's member runs to that beam's dobby.
- **G2** (Case 1): a live-driver refusal never counts as a failure and never mails the orch.
- **G3** (Case 2): a stop the live batten driver retries itself gets no run-watch line and no autonomy forward.
- **G4** (Case 2): a line comes only once the retries give up or the stop needs the orch.

**Changes and the decision each traces to:**
- **C1** `internal/hubgeom/parentof.go`: adds `ParentOfRecorded` and makes `ParentOf` delegate to it. Traces to G1.
- **C2** `internal/battencli/dobbyreads.go`: `DobbyParents` keeps board-decided answers apart from recorded ones, and `ForgetBoardAnswers` drops them. With its test in `dobbyreading_test.go`, it traces to G1.
- **C3** `internal/beamcli/dobbydeps.go`: `TickStarts` also calls `parents.ForgetBoardAnswers()`. Traces to G1.
- **C4** `internal/sheddriver/drive.go` and `doc.go`: adds `DriveLock.RefusalExit`, which `DriveVerb` returns, plus a new `TestDriveVerb` row. G2's exit code forces this mechanism, so it traces to G2.
- **C5** `internal/battencli/drive.go`: `battenDriveLock` sets `RefusalExit: dobbyengine.PassExitDriverLive`. The `run_test.go` exit-code rows and the doc-comment commits c1dd78db8 and 03ee590a7 are edits it forces. Traces to G2.
- **C6** `internal/dobbyengine/geometry.go`, `passes.go` and `doc.go`: adds `PassExitDriverLive = 82` and makes `passExited` count it as no failure. With its `passes_test.go` case, it traces to G2.
- **C7** `internal/dobbyengine/runwatch.go` and `doc.go`: `driverSettles` suppresses the watch line while the driver lock is held. With two `runwatch_test.go` rows, it traces to G3 and G4. The autonomy forward goes through `handRunWatchLine`, which wraps `RunWatch.Post`, so suppressing the line also suppresses the forward.

**Decisions and the changes that build them:**
- **G1**: C1, C2, C3.
- **G2**: C4, C5, C6 build the failing-pass count. The "never mails the orch" half is built only for passes after the first (see finding 1).
- **G3**: C7.
- **G4**: C7. The line comes once the lock frees after a hand-back. A stop that needs the orch is handed back by the driver, which then releases the lock.

No change traces to no decision, so there is no unrequested scope.

**Findings**

1. **LOW, scope.** Location: `internal/dobbyengine/starts.go:722-745` (`firstPassExited`). G2 is built only partly. A first pass that exits `PassExitDriverLive` and leaves no status file still falls through to the default branch. There `refusedStart` → `recordRefusal` posts a notice to the orch with the text "a batten driver already drives this run". `passExited` gained a `PassExitDriverLive` case, but `firstPassExited` has no such case beside `PassExitCovered`. The entry says the dobby never mails the orch about the live-driver refusal. This is reachable when a first pass meets a driver that holds the lock before it has written the status file.
   - Evidence: `internal/dobbyengine/starts.go:731-745` (switch with only a `PassExitCovered` case) and `internal/dobbyengine/passes.go:599`.

I made no tool calls and created no throwaway repository.
