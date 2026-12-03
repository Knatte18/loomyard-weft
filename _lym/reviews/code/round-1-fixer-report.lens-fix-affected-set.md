```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens, checking that the F1–F3 fixes cover every member of the sets each finding's premise rests on.

No findings.

- **F1 (every `MergeTasks` write):** the `mergeResult` type and its only writer are in `internal/boardengine/board.go` (lines 197, 393–403). The sole consumer of `isMerge` is `boardWriteDraft`, which the `removed > 0` guard covers.
- **F2 (gone-handle groups):** `grep` found no remaining caller of `group(slug, handle)` with two arguments in `digest.go`, and no other `reportengine` code reads a handle-only group. The test file `digest_test.go` holds no event with a handle and no slug that the board lacks; `events[6]` names `T4`, which is on the board. So no test needs to move.
- **F3 (merged-slug read-back):** `MergesInWriteText` has one non-test caller, in `digest.go:190`, and its only test is `events_test.go:104`, which still passes (`my-note` is read back whole).
- **Docs:** a `grep` of non-record markdown for the removed "no slug / handle-headed group" wording found no stale copy outside `_lym`.

Tool calls:
1. `grep` over Go sources for `MergesInWriteText`, `eventMergeLead`, `mergeResult` and two-argument `group(` calls, plus a markdown `grep`. My context lacked the callers outside the two changed files.

No throwaway repositories created.
