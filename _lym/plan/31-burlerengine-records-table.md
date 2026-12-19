# Card 31 — burlerengine-records-table

**Create:**
- `internal/burlerengine/export_test.go`
- `plan:internal/burlerengine#KeepAssistReports` -> `var KeepAssistReports = keepAssistReports`
- `plan:internal/burlerengine_test#TestParentAskAndAssistRecordMoves` -> `func TestParentAskAndAssistRecordMoves(t *testing.T)`

**Delete:**
- `internal/burlerengine/parentask_lookup_test.go`
- `internal/burlerengine_test#TestClearParentAsk`
- `internal/burlerengine_test#TestParentAsks_RecordAndMoveForward`
- `internal/burlerengine_test#TestAnswerParentAsk`
- `internal/burlerengine_test#TestAnswerParentAsk_FailedWriteAtDeadline`
- `internal/burlerengine_test#TestAnswerParentAsk_RacingTheDeadline`
- `internal/burlerengine_test#TestParentAskRecord_RoundAsk`
- `internal/burlerengine_test#TestEndParentAsk`
- `internal/burlerengine_test#TestSettleParentAsk`
- `internal/burlerengine_test#TestParentAsks_KeptCopies`
- `internal/burlerengine#TestKeepAssistReports`
- `internal/burlerengine#TestKeepAssistReports_MissingLenses`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/burlerengine#keepAssistReports`
- `internal/burlerengine/doc.go`

**After:**
- `30-burlerengine-prompt-table`

**Intent:** Fold `internal/burlerengine`'s parent-ask and assist record moves into one table, `TestParentAskAndAssistRecordMoves`, in `parentreview_test.go`, package `burlerengine_test` (D4).

Each row starts from records the row writes by hand, calls one record move through the package's surface, and asserts the records it leaves and its refusal, from literals:
- the parent-ask moves: record, the forward-only state moves and `ExpireParentAsk`, clear, answer with its refusals, a failed write at the deadline and an answer racing the deadline, the round ask, end and settle, and the kept copies;
- the latest-ask lookups by tag and seed (`parentask_lookup_test.go`'s `TestParentAskRecord_LatestLookups`);
- the assist report moves: the reports of assistants that end done copied beside the review file, and the missing-lens cases.
The assist rows reach the unexported `keepAssistReports` through `KeepAssistReports`, which the new `export_test.go`, `untagged`, in package `burlerengine`, exposes to the external test package, as `PATTERN-test-only-code` admits.
The parent-ask helpers of `parentreview_test.go`, such as `recordParentAsks`, `parentAskStates` and `expireAt`, stay and serve the rows.
`TestReadParentReport`, `TestParentCopyPath` and `TestParentCoverageGateEntry_Gate` stay for the deletion card; `TestParentAsks_KeptCopiesAcrossProcesses`, the kept `tier1` test, and its `TestMain` branch are not touched.
`parentask_lookup_test.go` is deleted whole: its one test, `TestParentAskRecord_LatestLookups`, becomes the lookup rows.
The `//testtiming:keep` marker at `parentreview_test.go:585` stays on `TestParentCopyPath`,
and its reason names `TestParentAskAndAssistRecordMoves`' settle rows in place of the settle test;
those rows take the copy's path, the one expected value that is no literal, from `ParentCopyPath`, as the settle test does,
so the literal suffix stays `TestParentCopyPath`'s own assertion.
The prompt card before this one already removed the two keep reasons in `template_test.go` that named `TestAnswerParentAsk`, so no text names a removed test.

Each deleted test gets its ledger line in the `burlerengine` section, naming its rows.
Estimate: 0 seconds added to one `tier0` run.

**ImpactSummary:** Twelve burlerengine record tests and one test file fold into one table, with one export-for-test added; production code and other packages are untouched.
