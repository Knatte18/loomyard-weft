```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: checking which test pins each critical behaviour the diff adds.

**Per critical behaviour, the test that pins it:**
1. A judge ask is recorded and answered, then committed, with no ask record at snapshot time. The record copy and the `ask-1.report.yaml` copy are exempt, so no change is named. This was the regression in the issue. Pinned by `TestJudgeSnapshot/JudgeAskAnsweredAndCommittedIsNoChange`.
2. An earlier non-judge ask changed during the session is named. Pinned by `TestJudgeSnapshot/ReviewAskEndedBesideAJudgeAskIsNamed`.
3. A non-judge ask added during the session is named. Pinned by `TestJudgeSnapshot/ReviewAskAddedIsNamed`.
4. The snapshot keeps a copy of the kept ask record, and the guard compares against it. A record that already held asks before the judge session stays exempt when the session only adds or changes judge asks. **Pinned by none.**
5. Removed or reordered earlier asks are named (the `len(now.Asks) < len(before.Asks)` check and the in-place compare). Pinned by none, but this is a single branch and gets no finding of its own. It is covered by finding 1's missing row only to the extent that row exercises a non-empty base.

**Findings**

- **MEDIUM**, class `design`. Location: `internal/driftengine/judgesnapshot_test.go:510-545`, rows of `TestJudgeSnapshot`.
  - Summary: No test pins the snapshot copy of the kept ask record that the exemption depends on. No row has the record holding an earlier ask at snapshot time and the session then adding or answering a judge ask, with no change expected.
  - In every new row, the outcome stays the same if `TakeJudgeSnapshot` never copies `asks.json`, or if `judgeAskCopies` ignores the copy:
    - `JudgeAskAnsweredAndCommittedIsNoChange` starts with no record, so its base is empty either way.
    - `ReviewAskEndedBesideAJudgeAskIsNamed` gets the same answer with an empty base, because ask 1 is not a judge's and fails the `i >= len(before.Asks) && !judges` branch.
  - Why it matters: in production the record usually already holds Discussion-Review asks before Drift-Verify. If the copy breaks (wrong path, cleared copy, wrong file read), the run halts again on every judge answer, which is the regression the issue describes, and every row still passes.
  - Fix: add one row to `TestJudgeSnapshot`. The `before` step records a review ask through `recordTestAsk`. The `after` step records and answers a judge ask, with the record and its report copy committed. Expect `nil`.
  - Evidence: `internal/driftengine/judgesnapshot_test.go:510-545` and the table loop at `:557-571`; `internal/driftengine/judgesnapshot.go:219-229` and `:455-470`.

No narrow-test findings: the three rows are rows of the existing broad table, and each covers a distinct branch.

Tool calls:
- `sed -n 540,580p internal/driftengine/judgesnapshot_test.go`: the table loop's order of `before`, snapshot, `after` and `Changes`. My context had the test rows and the line numbers of the loop, but not its body.

No throwaway repositories created.
