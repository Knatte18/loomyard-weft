```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff for correctness (code-correctness lens).

**Functions and branches checked, with the case run for each**

- `boardCriticalSectionRollingBack`, early returns before the save (missing Readme, mkdir, lock path, lock, load, checkExpected, fn error, each check* refusal, save failure): every one returns `nil, "", err`. Nothing is saved, so an empty warning is right. Correct.
- `boardCriticalSectionRollingBack`, noWrite path (promote of an entry that is already a task): returns `skipped.result, "", nil`. No render runs, so there is no warning. Correct.
- `boardCriticalSectionRollingBack`, afterSave fails (from `UpsertTaskWithRecord`, which never fails it): returns `nil, "", rolledBack(err)`. The render never ran, so the empty warning is right. Correct.
- `boardCriticalSectionRollingBack`, render fails on a rerenderOnly (`Rerender` with Home.md a directory): returns `nil, "", "render: …"`. The error is kept and no warning is added. Correct.
- `boardCriticalSectionRollingBack`, render fails after a save (upsert with Home.md a directory): logs `"boardengine: "+renderFailedWarning`, which matches the old log text word for word. It sets `renderWarning` to the constant plus `(cause: &lt;err&gt;)` and returns the result, the warning and `recordErr` (nil). Correct.
- `boardCriticalSectionRollingBack`, render succeeds: returns `result, "", recordErr`. Correct.
- `boardCriticalSectionRollingBack`, DecisionRecordError together with a render failure: returns `result, warning, recordErr`. Its only producer is the rename path in `followDecisionRecords` (decision.go:146). `Rename` goes through `boardCriticalSection`, which drops the warning on purpose. No writeReporting caller renames, so no warning is lost by the early `err != nil` return in `writeReporting` or `UpsertTaskWithRecord`. Correct.
- `boardCriticalSection`, any write with no report (SetStatus, RemoveTask, Rename, …): returns `result, err` with the warning dropped and the log still written. Return values are unchanged from before. Correct.
- `writeReporting`, render failure with fn succeeding: the report is computed inside fn, then `report.RenderWarning` is set after the call. Correct.
- `writeReporting`, fn error: returns an empty report and err, as before. Correct.
- `UpsertTaskWithRecord`: before the change, `boardCriticalSection(fn, afterSave)` called `RollingBack(fn, afterSave, nil)`. Now it calls `RollingBack(fn, afterSave, nil)` directly, so behaviour is identical. The error path still restores the record when `recordWritten &amp;&amp; !saved`. On success, `report.RenderWarning` is set. Correct.
- `RewriteEntrySettings`: discards the new value with `_, _, err`, and its behaviour is unchanged. Correct.
- `SetDeps`: on success it returns the full report. On error, `writeReporting` gives an empty `WriteReport{}` and err. Every caller ignores the report on err. Correct.
- `UpsertTaskReporting` and `PromoteTo`: copy `report.RenderWarning`. On error both return a zero result. Correct.
- boardcli upsert with `--record-file`: copies `report.RenderWarning` into `result`. Without the flag the warning comes through `UpsertTaskReporting`. Correct.
- boardcli `upsert-batch` and `merge`: `joinNotices(StepsWarning, RenderWarning)`. With both empty the result is `""`, so no warning key is added. Correct.
- boardcli `set-deps`: with no siblings and no warning the output is `output.Ok(out, map{})`. That is the same envelope `outputSuccessWithNotice` built, so the envelope is unchanged. Correct.
- boardcli `promote`: the joined warnings now include RenderWarning. Correct.
- boardserve `applyWrite` (create/edit) and `promote`: `joinWarnings` gets the extra argument. With an error the result is zero and the empty warning is discarded because `err != nil`. Correct.
- `TestRenderFailureAfterTheSaveKeepsTheWrite`: the first upsert renders Home.md as a file. The test removes it and then makes it a directory, so the render-after-save failure and the failed `Rerender` are both still reached. Correct.
- `stepRenderFailureWarning`: the warning check runs on every row, including set-deps. The sibling notice goes under `"notice"`, not `"warning"`, so it cannot satisfy the check. Correct.

**Findings:** none.

**Tool calls**
1. Read the `UpsertTaskReporting` body in siblings.go:186-208 and the `Rename` caller in rename.go:36-46. My context had only the diff hunk for the first and nothing showing how the second handles DecisionRecordError.

I created no throwaway repositories.
