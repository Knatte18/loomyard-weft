```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: whether the fixer's changes to the decision record and support log still agree with the sections around them.

**Findings**

1. **MEDIUM.** Changed text: D5's new paragraph (the one that keeps `recordbatch_git_test.go`, `recoverbatch_git_test.go` and `parentmerge_test.go` as standing fakes) and D6's new record-batch sentence. Its twins in D4 and in the one-rig acceptance criterion were not updated.
   - **Summary:** D5 and D6 keep these tests, but D4 and its criterion still allow no fixture builder beyond the tier2/tier3 tests, the git wrapper's tests and `newRunFixture`. A plan cannot keep the tests and meet the criterion unless it moves them onto the rig, and D5 only permits that move ("Moving one of them onto the rig is no new use of its stand-ins"). It does not require it.
   - **Evidence:** the kept tests build their own scratch-repository fixtures:
     - `newRecordScenario` and `newRealRecordFixture` at `internal/websterengine/recordbatch_git_test.go:33` and `:51`;
     - `newSuspectScenario` and `newRecoverFixtureOver` at `internal/websterengine/recoverbatch_git_test.go:31` and `:44`;
     - `newBeginFixture` at `internal/websterengine/parentmerge_test.go:27`;
     - `newSkipGitVerbsFixture` in `internal/webstercli/secretpaths_test.go` (`TestRecordBatchCmd_SecretPaths`).

     The changed D4 sentence and its criterion exempt only "`newRunFixture`". The F7 fix gave that exemption for one standing fake, and the F6 fix's standing fakes did not get the same treatment.
   - **Fix direction:** either exempt these standing fakes' builders in D4 and its criterion as well, or have D5 and D6 require the move onto the rig.

2. **MEDIUM.** Changed text: D5's flow list, which drops the parent-merge wedge bullet and leaves three flows.
   - **Summary:** this contradicts the parent's added entry "D5 drops the run-level flow", which says "D5 keeps its other four flows." The wedge was one of those four. Nothing in the record says which text wins.
   - **Evidence:** the quote is from the added entry. D5 now lists only the bracket, verify-gate, and reset-and-archive flows.
   - **Note:** the fixer cannot edit the parent's entry, so the parent needs to know this.

3. **LOW.** Changed text: D5's "Their choices are `webstercore` rows (D2)".
   - **Summary:** this covers the uncommitted-paths prompt and recover-batch's spawn and attach. D2 lists no family for either. D2 lists only recover-batch's done, failed or running choice, and the prompt is wording that D7 deletes.
   - **Evidence:** D2's bullet list. There is no prompt or spawn/attach family in it.

4. **LOW.** Changed text: the fifth acceptance criterion's first clause, which now adds "bar what `TestRun_RefusesBeforeSpawn` builds on".
   - **Summary:** the same bullet still ends "the only exemptions kept are the clock, sleeper and id source and `gateFake`'s … seams". That ending does not list the new exemption, so the bullet contradicts itself.
   - **Evidence:** the text of the criterion's bullet.

I created no throwaway repository.

Tool calls:
- One `grep`/`sed` over `recordbatch_git_test.go`, `recoverbatch_git_test.go`, `parentmerge_test.go` and `verbs_test.go:741-760`, to find the fixture builders the kept standing-fake tests use. My context held only their fake-reference counts, not their builders.
