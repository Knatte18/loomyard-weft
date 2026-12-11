```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changed signatures, outputs and messages force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **`boardCriticalSectionRollingBack` now returns three values.** Its callers are `boardCriticalSection` (board.go:103), `writeReporting` (siblings.go:141), `UpsertTaskWithRecord` (recordupsert.go:53) and `RewriteEntrySettings` (runsettings.go:44). All four are updated. Its doc comment is updated (board.go ~131). Covered.
2. **`boardCriticalSection` drops the warning.** Its callers in intake, decision, projectrelease, beamend, queue, rename, sketch, raddlefile and board.go keep their signatures. The doc line "It drops the render warning, which the log still carries" is added. Covered. Whether those writes should carry the warning is a scope question, outside this lens.
3. **`SetDeps` now returns `WriteReport` instead of `[]Sibling`.**
   - Callers: cli.go:1315 and siblings_test.go:38 are updated.
   - These callers discard the first value with `_`, so they need no change: runlock_test.go:79/137, project_test.go:76/101/109/112, handles_test.go:101, board_test.go:826, sketch_test.go:442 and autonomyengine/release_test.go:112.
   - The boardengine/doc.go Siblings section ("SetDeps, UpsertTaskReporting, UpsertTasksBatch and MergeTasks return the siblings.", doc.go:488) is still true through the report.
   - Covered.
4. **`RenderWarning` field on `WriteReport`, `UpsertResult` and `PromoteResult`.**
   - Readers: cli.go promote (~289), upsert and record upsert (~781, ~789), upsert-batch (~867), merge (~1269) and set-deps (~1319); boardserve/write.go:139 and :194.
   - `UpsertTask` (board.go ~325) drops it by its existing signature.
   - `FileFrontTask` (front.go:62) discards the whole report. The engine doc says "Every write that returns a report", and `FileFrontTask` returns no report, so the doc stays true.
   - Doc comments updated: `SetDeps`, `UpsertTaskReporting`, `PromoteTo`, `UpsertTaskWithRecord` and `writeReporting`. **Not updated:** `MergeTasks` and `UpsertTasksBatch` (see finding 1).
5. **The log line now reads its text from `renderFailedWarning`.** The text is word for word the old literal. The rest of this message set:
   - board_test.go asserts the new prefix, and cli_test.go asserts substrings.
   - The two `docs/research` mentions are dated study reports, not current-state docs.
   - Covered.
6. **set-deps CLI envelope moved from `outputSuccessWithNotice` to `outputOkWithNoticeAndWarning(map[string]any{}, …)`.** With no warning, the envelope is the same `{ok, notice?}`.
   - help_test.go:104–106 asserts `slug`, `depends_on`, `notice` and `Example`, and the new Long text still has all four.
   - payload_test.go:36 reads only the payload declaration.
   - No stencil or doc outside `internal/boardcli` describes set-deps' output.
   - Covered.
7. **CLI help and package docs.**
   - boardcli/doc.go: "Those four verbs and `set-deps`" matches upsert, upsert-batch, merge and promote, which is what the code warns on.
   - boardserve/doc.go: names create, edit and promote, matching write.go.
   - boardengine/doc.go ~511: lists the same set.
   - Covered.
8. **PATTERN and commit message.** No PATTERN changes are declared. No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is needed. The commit message's claims (which verbs, server create/edit/promote) match the diff.

**Findings**

1. **LOW · consistency** — internal/boardengine/board.go `MergeTasks` (~466) and `UpsertTasksBatch` (~484) doc comments.
   - Summary: both doc comments list the contents of the report they return, and neither names the new render warning. The diff updated the matching line on `SetDeps`, `UpsertTaskReporting`, `PromoteTo` and `UpsertTaskWithRecord`.
   - Evidence: board.go "It also returns the merge's report: the siblings it created and the steps warning of the task it upserted." and "It returns the write's report: the siblings it created and the steps warning of each task it left warning.", against siblings.go:122–124, where `WriteReport` gains `RenderWarning`.

No throwaway repositories were created.

**Tool calls**
- grep for the warning text, set-deps output wording and the engine doc lines naming `MergeTasks` and `UpsertTasksBatch`: my context had not searched docs, stencils or fixtures outside the diff.
- Read boardengine/doc.go 480–495 and grep for set-deps readers in the boardcli tests: I needed the Siblings section text and any tests reading set-deps.
- Read boardcli/help_test.go 95–150: to check whether the set-deps help assertions still match the changed Long text.
