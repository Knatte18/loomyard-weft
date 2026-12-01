```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens, which finds for each behaviour the diff adds or changes the test row that pins it.

**Behaviour → pinning test**
- Fork-count warning names its transcripts and says the verdict is unchanged → `TestRecordBatch_MultipleNewTranscriptsWarnsNeverErrors` (exact string).
- `ParseReport` second decode for plain `need`, `reason` and `holds` holding `: ` → `TestParseReport_ReadsAPlainFreeTextValueHoldingAColon`. `journal`: none. Still refused when broken in another way: `BrokenOtherwise` row.
- `signature_changes` parse, round-trip and Distill → `TestReport_RoundTrip` "OK with signature changes". Validation of a missing target or missing built → `TestParseReport_Rejects` (two rows).
- Progress lines render signature changes, collapsed to one line → `TestRenderBatchLists` signature-changes row.
- `digestSummaryLine` " signature changes=" on the next batch's digest line → **none**.
- Master template digest field list → `TestMasterTemplate_QuotesBulletLists` (row extended).
- `CreateTargets`, `UnmatchedDropReasons` → `TestUnmatchedDropReasons`. `ClosestCreateTarget` tie-break (the earliest wins) → none (minor).
- `PostBatchChecks` appends unmatched-drop reasons → `TestPostBatchChecks_DroppedCreateSkipsItsDoneCheck/AMisspelledDropIsNamedWithTheCardsSpelling`.
- `dropsUnmatchedRefusal` (misspelled, no plan, no Create target) → `TestDecisionVerb_Refusals` (three rows). The refusal when `createTargets` errors (an unparsable plan) → **none**.
- `planCreateTargetsReader` (absent overview gives found false; a parse error is returned) → **none**.
- `createTargetWayForward` exhausted with drop, and exhausted with a signature mismatch → `TestFailCardNotDone_WayForward` (two rows). Non-exhausted `createWays` with the new drop step → existing rows with the updated constant.
- `failCardNotDone` records `DoneCheckReport` → asserted non-empty in `TestRecheckFailedBatch_OtherFailuresAreLeftToTheRecovery`. It keeps the earlier name on a re-fail → covered indirectly: `DropRecordedAfterTheFailureClearsTheBatch` re-checks again after a re-fail.
- `failBatch` clears `DoneCheckReport` on any other failure → **none**. The "FailedOnAnotherFinding" row blanks the field by hand instead of driving a real non-done-check failure.
- `RecheckFailedBatch`:
  - re-fail with a misspelled drop → `DropRecordedAfterTheFailureClearsTheBatch`.
  - pass when the drop is spelled as the card spells it, recoveries exhausted, and a no-op on a done batch → same test.
  - not applicable for: another finding, HEAD moved, suspect path, report gone → `OtherFailuresAreLeftToTheRecovery`.
  - not applicable for: uncheckable entries, an unrendered amendment, an archived report that is not OK → **none**.
- `lastFailureClause` in the `recovery_exhausted` refusal → **none**. No test asserts "its last attempt failed".
- `deadEndBatchError` naming recover-batch for a recheckable batch → **none**. No test reaches the "re-runs its done-checks at HEAD" text.
- CLI `recover-batch` re-check branch (save, release, sync, `"rechecked": true` envelope; on a re-fail, sync before the spawn error; re-check warnings joined to the result) → **none**.

**Findings**
1. MEDIUM, design: the CLI re-check outcomes have no test.
   - Location: `internal/webstercli/recoverbatch.go:254-293, 347`.
   - Uncovered: the done envelope with `rechecked: true`, and the state save and sync on both rechecked and re-failed. Also uncovered: a re-check error refusing before the spawn, and `recheckWarnings` prepended to the result. No webstercli test contains "rechecked" (grep).
2. MEDIUM, design: the dead-end refusal's new recover-batch way forward for a recheckable batch is reached by no test.
   - Location: `internal/websterengine/runlevel.go:1219-1223`.
   - Evidence: `runlevel_test.go:200-218` asserts only the old text, and no test contains "re-runs its done-checks at HEAD".
   - PATTERN-refusal-way-forward requires a test that reaches the changed refusal text.
3. MEDIUM, design: the `lastFailureClause` text added to the `recovery_exhausted` refusal is asserted nowhere.
   - Location: `internal/websterengine/recoverbatch.go:600-601, 671-676`.
   - Evidence: no test contains "its last attempt failed". Existing exhausted tests (`recoverbatch_test.go:1525`, `beginbatch_test.go:233`) check only `errors.Is`.
4. MEDIUM, design: two parts of the drop refusal are untested.
   - Location: `internal/loomcli/decision.go:1123-1126, 1322-1337`.
   - The new refusal when reading the plan's Create targets fails is reached by no row: the fake `createTargets` always returns a nil error, at `decision_test.go:394`.
   - The production reader `planCreateTargetsReader` is never exercised: its absent-overview and parse-error branches are uncovered.
5. LOW, design: no row pins the next-batch digest line.
   - Location: `internal/websterengine/beginbatch.go:177-179`.
   - `digestSummaryLine`'s " signature changes=" segment, which carries signature changes to the next batch, is asserted by no test. No test contains "signature changes=".
6. LOW, design: `failBatch` clearing `DoneCheckReport` is unpinned.
   - Location: `internal/websterengine/batchfail.go:158`.
   - `OtherFailuresAreLeftToTheRecovery/FailedOnAnotherFinding` sets the field to "" by hand (`recheckbatch_test.go:291`) instead of driving a non-done-check failure, so removing line 158 would pass every test.
7. LOW, design: three `recheckable` exclusions have no row.
   - Location: `internal/websterengine/recheckbatch.go:95-98, 123-125`.
   - Uncovered: non-empty `Uncheckable`, an unrendered amendment, and an archived report whose status is not OK. The table at `recheckbatch_test.go:291-297` has none of these rows.
8. LOW, design: the `journal` key is not covered.
   - Location: `internal/runplan/report.go:322`.
   - The colon-quoting regex covers `need`, `journal`, `reason` and `holds`, but no test row writes a plain `journal` value holding `: ` (`report_test.go:454-473`).

No throwaway repositories were created.

Tool calls:
1. Grep of `_test.go` files for the new texts and symbols ("signature changes=", recovery_exhausted, ErrBatchDeadEnd, DoneCheckReport, planCreateTargetsReader, SignatureChanges). My context held only the diff's own test hunks, not which existing tests reach each changed behaviour.
