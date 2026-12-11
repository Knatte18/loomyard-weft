---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/boardengine/board.go#boardCriticalSection
    summary: "The goal asks for the render warning on every write's return path, including Go callers such as the web server, but writes through boardCriticalSection (SetStatus, RemoveTask, Rename, Prune, intake, queue, sketch, decision, beamend, projectrelease, raddlefile) and FileFrontTask still drop it, so set-status, remove, rename and prune print no warning and the web server's release, draft and undraft answer without it"
    fix: "Make boardCriticalSection return the render warning as boardCriticalSectionRollingBack does: (any, string, error). In each public write method built on it whose result reaches a CLI verb or the web server, return the warning: at least SetStatus (board.go), RemoveTask (board.go), Rename (rename.go) and Prune (board.go), adding a string return or a RenderWarning field to the result type it already returns. In internal/boardcli/cli.go, print it under the envelope's warning key through outputOkWithNoticeAndWarning for set-status, remove, rename and prune, and name it in each verb's Long help. In internal/boardserve/write.go, have setStatus return the warning and join it into applyWrite's warning in the default branch, and widen the boardserve/doc.go line to name release, draft and undraft. In internal/boardengine/front.go#FileFrontTask, return report.RenderWarning to its caller instead of discarding the report. Update the boardengine/doc.go and boardcli/doc.go lines that list the warning's writes. Unverified: how the fronttask package's caller surfaces FileFrontTask's output; I did not read it. Extend stepRenderFailureWarning in internal/boardcli/cli_test.go with rows for the new verbs rather than adding a test."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/board.go#MergeTasks
    summary: The doc comments of MergeTasks and UpsertTasksBatch list what their returned report holds and omit the new render warning, while the diff updated the same line on SetDeps, UpsertTaskReporting, PromoteTo and UpsertTaskWithRecord
    fix: "In internal/boardengine/board.go, extend the MergeTasks doc line ending \"the siblings it created and the steps warning of the task it upserted.\" and the UpsertTasksBatch doc line ending \"the siblings it created and the steps warning of each task it left warning.\" to also name the warning of a render that failed after the save, worded as on SetDeps."
---

### [MEDIUM] The render warning reaches only the writes that already returned a report

**Location:** `internal/boardengine/board.go#boardCriticalSection`

**Issue:** The goal states the gap as "A lym board caller reading JSON output gets no `warning` key, and Go callers such as the web server get nothing", and it names the change as one that "would change every write method's return path".
The diff carries the warning only through `writeReporting` and `UpsertTaskWithRecord`.
`boardCriticalSection` now drops it on purpose (board.go:100-104), so every write built on it still returns nothing:
`SetStatus`, `SetRunStatus`, `RemoveTask` and `Prune` in board.go, plus rename.go, intake.go, queue.go, sketch.go, decision.go, beamend.go, projectrelease.go and raddlefile.go.
`FileFrontTask` (front.go:62) discards the report it already holds.
So `lym board set-status`, `remove`, `rename` and `prune` still print no `warning`.
The web server's release, draft and undraft (`setStatus` in boardserve/write.go) still answer their page without it, which is the Go-caller gap the goal names.
The change description's "Scope: writes that return a report" narrows the goal on the writer's own claim, and the decision record carries no ruling or added entry that accepts that narrowing.
The narrowing is stated openly in the summary and in the new `boardCriticalSection` doc line, so this is a scope gap and not a hidden one.

### [LOW] MergeTasks and UpsertTasksBatch doc comments omit the render warning

**Location:** `internal/boardengine/board.go#MergeTasks`

**Issue:** Both doc comments spell out what the returned `WriteReport` holds: siblings and steps warning.
`WriteReport` now also carries `RenderWarning` (siblings.go), and the diff updated the matching sentence on `SetDeps`, `UpsertTaskReporting`, `PromoteTo` and `UpsertTaskWithRecord`, but not on these two.
A reader of either doc comment cannot tell that the report may carry a render warning.

## Rejected

- The code-scope lens's separate LOW on `FileFrontTask` discarding its report: this is the same gap as F1 and is folded into it.
- A dropped render warning on the `*DecisionRecordError` path of `writeReporting` and `UpsertTaskWithRecord`: only a rename produces that error, and renames go through `boardCriticalSection`, so neither caller can receive it (decision.go:146, rename.go:39).
- The set-deps envelope change: with no siblings and no warning, `outputOkWithNoticeAndWarning(map[string]any{}, "", "")` writes the same `{"ok":true}` that `outputSuccessWithNotice` wrote, so the success envelope is unchanged.
- `TestRenderFailureAfterTheSaveKeepsTheWrite` still reaches the render-after-save failure and the failed `Rerender`: the first upsert renders Home.md, the test removes it and makes the path a directory, and the next write's render then fails.
- `stepRenderFailureWarning`'s set-deps row: its warning assertion runs on every row, and the sibling notice goes under `notice`, so it cannot satisfy the `warning` check by accident.
- The `renderFailedWarning` log text: `"boardengine: "+renderFailedWarning` matches the old literal word for word.
- Merge danger `two-way`: the only output change adds an optional `warning` key to a JSON envelope and Go result types, which changes no record or board format and no config meaning. `board` covers the blast radius.
