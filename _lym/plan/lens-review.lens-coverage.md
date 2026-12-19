```yaml
lens: coverage
outcome: reported
```

Coverage lens: every decision and acceptance criterion of the record mapped to its card and test, with defects reported.

1. **BLOCKING** — D4/D5 and the criterion "TestParentMergeBetweenForkCommitAndRecordBatch is kept and passes with unchanged expected values". Card 15 step 5 deletes `newScratchRepo`, but the tests card 15 step 4 keeps are built on it, so the kept tests stop compiling. Evidence: `internal/websterengine/parentmerge_test.go:29`, `recordbatch_git_test.go:35,463` and `recoverbatch_git_test.go:33` all call `newScratchRepo(t)`. Fix: keep `newScratchRepo` while those standing fakes need it, or move them onto `webRig`.

2. **MEDIUM** — D3, and the criterion that no kept test's expected value changes. Card 15 step 4 moves standing-fake tests that reach git through `fakeGit` onto `newRealRecordFixture`/`newRecoverFixtureOver` over real git. This contradicts card 15 step 5, which keeps "what `newRunFixture`, `newRecordFixtureOver`, `newRecoverFixtureOver` and `newBeginFixture` still need". It also goes beyond D3, which keeps that `fakeGit` part "as a standing fake until the LLM stand-in exists". Real SHAs and a real index would also change values those tests pin, such as `fx.Index.deltaRanges`, so it breaks the unchanged-expected-values criterion. Fix: drop the move.

3. **MEDIUM** — D2's reset family, and the critical branch where a reset could discard foreign changes. The own-path rule (a failed write is no evidence; a recovery session's writes count; each entry is read through its recorded engine) lives in `ownTrackedPaths`, which no card moves. Card 2's `ForeignDirt` takes the own list as given. Card 14 sets `Engines` to nil, and card 15 deletes `TestPlanReset`. Evidence: `internal/websterengine/reset_integration_test.go:195,207,227,258` are the only steps holding the rule. After the cut no test fails if a failed write's path is exempted, and that would let a reset discard a change that is not the run's. Fix: a core row over the write events, or keep those steps as standing fakes.

4. **MEDIUM** — D2's rebaseline-after-binding rule (Regression330, a case that broke before). Card 8's `JudgeBegunCard` row only asserts that equal hashes read unchanged. The break was in the wiring: record-batch's binding did not move `CardHashes` (`runplan.PostBatchChecks` → `RestampFingerprint`). Card 8 deletes `rebaseline_git_test.go`'s `TestRebaseline_AfterRecordBatchBoundBegunCard_Regression330`, and no kept test asserts the moved hash: `recordbatch_git_test.go` has no `CardHashes` assertion (grep found none). Fix: keep the test as a standing fake, or add the moved-hash assertion to a kept `recordbatch_git_test.go` subtest.

5. **MEDIUM** — D2's CLI outcome "`fabricSync`'s committed answer when its record fails". Card 10's `StepFabricSync` row covers only skip versus open. The committed-with-error answer comes from `res.Committed()` returned beside the error (`internal/webstercli/sync.go:39-41`), and no row can fail on it. Card 10 claims its rows hold `TestFabricSync_ReportsCommittedWhenCorrespondenceRecordFails`, but no flow reaches that case: card 19 covers only path depths. It guards the records push after a landed commit (`reset.go:288-301`). Fix: make it a card 19 step, or keep the test.

6. **MEDIUM** — D6 reset bullet "host and tented", and the criterion that D6's flows pass through the cobra verbs. Card 18 leaves the tented route (`resetTented` → broker `RunKindWith`) out of every flow and argues it down to card 9's rows. The record lists tented in the flow, so this is an argued-away criterion with no `Added after Discussion` entry. Fix: add the step, or ask the parent to record the drop.

7. **MEDIUM** — the D3 criterion that no `webstercli` test file declares a hand-written `websterengine.Git`. `statusFailingGit` (`internal/webstercli/reset_test.go:912-921`, used at `:638`) is one. Card 21 neither deletes it nor names a row or flow holding the case it drives (the dirty-path read failing during reset).

8. **MEDIUM** — the D11 criterion that `docs/benchmarks/test-redundancy.md` holds sections for the three packages that name no deleted test. Under the parent's per-task decision no card edits that file, and the overview's Shared Decisions says so. The committed sections for `internal/websterengine` and `internal/webstercli` (lines 3285-3430) will still name the tests cards 15 and 21 delete. The plan neither meets the criterion nor records why it no longer applies. Fix: ask the parent to record the criterion's change.

9. **LOW** — the D3 criterion that tier0 `git_calls` is 0. Card 22 step 2 states "it is 0" as an expectation, with no step for a non-zero reading. No card lists which kept tier0 tests reach real git through a nil `Git`. The inventory says `report_test.go`'s `TestReport_RoundTrip` and `summary_test.go` use gitkit. A non-zero figure would then be found only at the end.

10. **LOW** — the `PATTERN-test-speed` constraint that tests call `t.Parallel` unless they touch process-global state. Cards 12, 13, 14 and 17-20 don't say whether the flows run in parallel or name the global state. The verify flow puts a built `lym` first on `PATH`, as `verifyGateRepo` does today, which is process-global.

11. **LOW** — the D9 before figure. The `webstercli` tier1 `git_calls` of 2149 is septim's record. The farm skipped `TestResetForTent_MovesOnlyTheOwnBranch` there and it re-ran on the local machine, so the figure may leave that test's git calls out. The overview doesn't say so, and card 22's after figure should be taken the same way.

Tool calls:
- grep of `recordbatch_git_test.go` for `CardHashes`, `webstercli` tests for `statusFailingGit`, `reset_integration_test.go` for the own-path steps, and `websterengine` tests for `newScratchRepo(` callers. My context lacked those line-level uses, which ground findings 1, 3, 4 and 7.
