```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with one concrete input.

**Cases run**
- `checkRunLocks`, with `correctsBody` false, on a beam project at `running · Beam-Await` whose body changes: refused with `*ProjectRecordLockedError`. Correct.
- `checkRunLocks`, with `correctsBody` true, on the same input: the body check is skipped. The `BeamRunLockedError` check on project, kind, recipe and beam still runs first. Correct.
- `checkRunLocks`, with `correctsBody` true, on a held entry at Finalize (`RunHolds` true) whose body changes: refused with `RunLockedError`, because the flag never reaches that branch. Correct.
- `board.go:218` with `isOperatorOrOrchSession(b.strandName)`:
  - `""` (the operator, and the viewer's forced `""` at `serveopen.go:111`) returns true.
  - `ly:orch` and `ly:locked:orch` return true.
  - `ly:task-a:loom` returns false.
  - An unparseable name returns false, so it is refused.
  - The CLI always sets `StrandName` from the environment (`boardcli/cli.go:202`).
  - Correct as written.
- `bodyEditRecordWarning` with a body change on a `ProjectRecordHeld` project:
  - Returns the new warning ahead of the stored-record checks. Correct.
  - On an unchanged body it falls through to the old path. Correct.
  - When `checkRunLocks` later refuses the write, `UpsertTaskReporting` returns the error and drops the warning. Correct.
- `UpsertTaskReporting` creating a new entry (`existed` false): no warning. Correct.
- `ProjectRecordLockedError.Error` with Slug `locked` and Status `running · Beam-Await`: the format has 3 verbs and 3 args. Correct.
- `replay.go` `changeEntry` with `replayCorrectsBody`: a local body edit made while the project stood at Preflight (any writer allowed), replayed onto an origin where the project now stands at Record-Write or later. **Wrong; see finding 1.**
- `replay.go` `removeEntry` with `replayCorrectsBody`: removing the beam project itself is refused by `!kept` → `BeamRunLockedError` before the body check. `dropReferences` touches only `DependsOn` and `Order`, never a body. The flag has no effect here. Correct, but it is never needed on this path.
- `runlock_test.go`:
  - The rows with a writer build a second `boardengine.New` with the same path and the row's `StrandName`. Correct.
  - `upsertBodyWarning` returns an error when the warning lacks the verb. Correct.
  - The comment placement is wrong; see finding 2.

**Findings**

1. MEDIUM, design. `internal/boardengine/replay.go:781-783` and `:832`.
   - **Summary:** The replay passes `correctsBody=true` on the claim that "the local write that made it already judged whether its writer may correct that body". That claim is false when the local write was judged against an earlier status.
   - **Example:** A run agent's body edit is made locally while the beam project stands at `running · Preflight`. Nothing refuses it there, because `ProjectRecordHeld` is false. It is replayed after origin's project has moved to Record-Write or Beam-Await.
   - **Effect:** `checkRunLocks(r.origin, …)` judges it against origin's held status and now lets it through. Before this change it was refused. So a run agent's edit lands on a record-held body after the record was written. No writer check applies and no record warning is shown.
   - **Evidence:** `replay.go:832` (judged against `r.origin`), the diff hunk at `replay.go:781-783`, and `runlock.go` `ProjectRecordHeld` / `recordFreeProducers` (Preflight is record-free).

2. LOW, consistency. `internal/boardengine/runlock_test.go:495-511` (diff lines 220-237).
   - **Summary:** The new `runAgent` const and `upsertBodyWarning` helper were inserted between `// upsertLocked returns an action upserting patch onto the entry "locked".` and `func upsertLocked`.
   - **Effect:** That line now opens `runAgent`'s doc comment, and `upsertLocked` is left with none.
   - **Evidence:** diff `002-internal-boardengine.diff:220-237`.

Outside my lens: `MergeTasks` and `UpsertTaskWithRecord` (`--record-file`) can change a held project's body but never call `bodyEditRecordWarning`, so neither reports the new warning (`boardcli/cli.go:779-781`, `board.go:432`). The affected-set lens should judge this.

I created no throwaway repository.

Tool calls:
1. Read `boardcli/cli.go:192-215`, the `replay.go` header and the location of `agentname.Parse`. My context lacked whether every CLI verb sets `StrandName`, and what the replay replays (local commits onto origin's tip).
