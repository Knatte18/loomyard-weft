```yaml
lens: code-tests
outcome: reported
```

Code-tests lens: for each behaviour the diff adds or fixes, the test that would catch its break, and any narrow tests that belong in a broad one.

**Behaviours and the test that covers each**
1. A one-slug listing reads only that slug's tags. Covered by the `TestListLanded` row "a listing of one slug lists and reads only that slug's tags" (`internal/reportengine/landed_test.go:107-115`, asserted at `:143-147`). Without the filter, the `to` tag's seed and status are read and the row fails. Not critical, but it is the task's own fix.
2. A derived run of the listed slug joins its landing with no unbounded walk of the parent branch or the board. Covered by the `TestListLanded` row at `landed_test.go:116-127`, asserted at `:148-156`.
   - On the old code, `Compute` runs with a zero `Since` and `readLandings` calls `Code.Log` with `Since` zero and `Limit` 0, so the row fails.
   - A floor set too late, such as the tag's own time, drops `L1` at hour 110 and fails the `commit: "L1"` check.
   - This is the decision record's "test over an archive tag".
3. `LLMSteps` is now created in the row literal (`runs.go:188`). Under `joinOnly`, `readRounds` no longer creates it, and `readLandings` writes `report.Runs[i].LLMSteps[...]` at `landings.go:143`. Without the literal, that write panics on a nil map. Covered by both derived rows of `TestListLanded`, the first row (`landed_test.go:56-69`) and the new one at `:116-127`. In each, `exactRun` with `finalizeDone` produces a full run (`landings_test.go:44-47`).
4. The `walkTagHistory` paging refactor (`visited` skip, early stop). Covered by the existing `TestCompute_Landings` rows at `landings_test.go:265` and `:333`. Both walk past more commits than the first page reads, so a skipped or lost commit fails them. Mis-joining a landing in a report is not critical as the rubric defines it, so the exact one-page-size boundary needs no row of its own.
5. Non-join callers keep `readSources`, the batten index and `readOlderLabels`. Covered by the existing `Compute` tests in the package, which run with `joinOnly` false. This is not new behaviour.
6. The `earliestLanding` branches have no row:
   - the task commit older than the pair's opening (moves the floor back);
   - the floor going to zero when the history ends before the opening;
   - a task commit the code repository does not hold.

   A mistake here only mis-joins or drops a landing in a read-only listing: no landed code, data, record or run state is affected. Under the rubric that is a missing single-case test, so no finding.
7. That the records-branch walks of a one-slug listing are bounded is not asserted. The assertion at `landed_test.go:149` checks only `w.code` and `w.board`, not `w.repo`. The commit message and the change description claim the records branch too. This is a performance property, not critical, so no finding.

**Narrow tests**
None. Both new cases are rows in the existing table-driven `TestListLanded`, and the new assertions run in its shared loop, not in new test functions.

**Findings**
None.

Tool calls:
- `grep` for the `exactRun` builder and the paging rows in `internal/reportengine/landings_test.go`. My context did not hold `landings_test.go`, which defines how `exactRun` builds the history below a tag and which rows reach past the first page.

I created no throwaway repositories.
