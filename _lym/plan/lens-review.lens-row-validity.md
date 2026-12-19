```yaml
lens: row-validity
outcome: reported
```

Lens row-validity: whether each planned test row reaches the branch it claims, would fail if the code were wrong, and is needed. Seven findings.

1. **MEDIUM** — Card 8, 330 regression row (D2 "rebaseline after a handle binding moved a recorded hash", D7). The planned `JudgeBegunCard` row can never fail on the regression it claims to hold.
   - The core row receives the recorded and current hash already equal and answers "unchanged". The bug was record-batch's binding not moving `Batches[n].CardHashes`, through `runplan.PostBatchChecks`/`RestampFingerprint`. No hand-built row can reach that.
   - `internal/websterengine/rebaseline_git_test.go:62-66` asserts the moved hash after a real `RecordBatch`. `internal/websterengine/rebaseline_git_test.go:73-75` then asserts that `Rebaseline` succeeds.
   - Card 8 names that test as held by the row, so card 15 may delete a broke-before regression test with no test left that fails on its cause.
   - Fix: keep `TestRebaseline_AfterRecordBatchBoundBegunCard_Regression330` as a standing fake next to `recordbatch_git_test.go`, or move it into a flow step.

2. **MEDIUM** — Card 13, `TestVerifyGateFlow` (D5 verify flow, D3).
   - Every step after the first needs outcome.yaml to name done. Otherwise `newVerifyGate` passes without verifying (`internal/websterengine/verifygate.go:543-551`), so the dirty, merge, takeover and hold steps never run.
   - Today's repository writes that file by hand (`internal/websterengine/verifygate_integration_test.go:60`). D3 names that hand-written `outcome.yaml` text as a stand-in for agent output, and no new test may use it.
   - Card 11's rig lists no writer for outcome.yaml, and card 13 says nothing about it.
   - Also unlisted: the gate command is a `lym gate test` call, which needs `lymbin.PutFirstOnPath`, and that makes the test non-parallel (`verifygate_integration_test.go:39-42`). Neither card 11 nor card 13 lists `internal/testkit/lymbin`.
   - Fix: name the real writer of a done outcome, or record why the row takes it as the module's own file. Add the lymbin helper to the rig.

3. **MEDIUM** — Card 14, `TestResetFlow` steps "a detached HEAD and the parent branch checked out refuse" (D3, D5).
   - `PlanReset` reads the branch only through the `ResetDeps.Branch` and `ParentBranch` closures.
   - Today's test fakes them by hand (`internal/websterengine/reset_integration_test.go:51-52,105,110`), and those closures stand in for `fabricengine`'s `CurrentBranch` and the CLI's parent lookup.
   - Card 14 names no real source for them, such as `hubforge.OpenFabric` then `CurrentBranch`. As written, the steps either use new hand-made closures, which breaks D3, or never reach the refusal.
   - Fix: list the real fabric handle on the card, or drop the steps and leave them to card 2's rows and card 18's CLI flow.

4. **MEDIUM** — Card 10, deletion of `TestBatchVerbs_RefuseUnderAPause` (D2 batch-pause refusal, D7).
   - The `BatchPauseRefusal` rows receive "claimed / still covered" as facts. The real `pauserecord.ReadCoverage` and `ClaimSession` wiring in `internal/webstercli/batchpause.go:50-72` is held by no flow: card 17's bracket flow has no pause step.
   - The row can't fail if `refuseCovered` stopped claiming Master into the pause. Yet card 10 says the rows hold that test's rule, so card 21 may delete it.
   - Fix: add a pause step to card 17, or keep the test.

5. **LOW** — Card 7, rows held for `TestRun_VerifyGate` and `TestRun_DoneOutcome`'s flaky case.
   - `SettleDone` takes the flaky warnings as an input. The real source, `VerifyGateNotes.Apply` writing summary.md and the friction note (`internal/websterengine/verifygate.go:128-144`), is reached by no row.
   - The row can't fail if Apply's output stopped reaching the warnings. That part of `TestRun_VerifyGate` ("a flaky verify keeps done with a warning") is not held by the rows the card names.

6. **LOW** — Card 1 `TestWayForwardSteps` repeats an existing test.
   - It repeats `internal/websterengine`'s `TestWayForwardSteps` (`findingtext_test.go`) while both exist, from card 1 through card 15. Admissible only because card 15 deletes the engine copy.
   - Card 15's step 2 deletes by "a kept row holds it", but it doesn't name this test. Name it explicitly, so the duplicate can't survive the cut.

7. **LOW** — Card 22 declaration heads `const builderCallCap = 0`.
   - The head is valid Go, but `0` is a value the scan would fail at any real count; the card calls it a placeholder.
   - The cap must be the count the scan reports after cards 15 and 21. The head would read better without a literal value.

Calls made:
- Read `scankit.AssertImportAllowlistNoStale` (`internal/testkit/scankit/scankit.go:628-652`) to check whether card 1's empty allowlist can pass. My context held only its name.
- Read `verifygate_integration_test.go` (its outcome, lymbin and `PATH` lines) and `reset_integration_test.go` (its `Branch` and `ParentBranch` lines) to check what the current flows hand-write. My context held only the summaries.
