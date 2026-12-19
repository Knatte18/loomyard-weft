```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether every decision, criterion and cross-reference the fix touched still agrees with the changed text.

**1. MEDIUM: D6's serial-test paragraph and the new "resume after the server is killed" subtest do not agree on `t.Chdir`.**
- **Changed text:** D6 says process-global state includes "`t.Chdir` (`smoke_resume_test.go`)", which goes into one serial test of its flow. D6's Recovery list folds `TestSmokeCrashRecovery` into the "resume after the server is killed" subtest and then deletes it.
- **Issue:** the only `t.Chdir` that leaves its file this way is `TestSmokeCrashRecovery`'s, at `internal/reedcli/smoke_resume_test.go:95`. The other one, at `:209`, belongs to `TestSmokeClaudeResumeRecallsCodeword`, the tier3 test that stays on its own. The Recovery subtest text does not say whether the folded subtest keeps `t.Chdir`, and so runs in Recovery's serial test, or moves to `clihelp.ExecuteIn` and runs in parallel.
- **Result:** as written, the serial paragraph names a state that no subtest the record describes is said to carry.

**2. LOW: D7's lower-package bullet now gives the wrong reason for the one deletion left in it.**
- **Changed text:** "it re-checks a rule a lower package tests: in reedcli, the rule cases of `TestStatus_ReportsRetiringPerStrand`, whose retiring key D6's CLI lifecycle flow asserts".
- **Issue:** the reason given is a kept reedcli flow, not a lower package. That fits D7's first bullet, "a D2 or D3 table row, or a kept flow, covers its behaviour", not the bullet it sits under.

**3. LOW: the support log's Turn 3 lines now contradict the revised record.**
- Turn 3 still says "D5 keeps the sole-strand removal as a family-1 subtest". D5 now keeps it as the contract test `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds`.
- Turn 3 still says "an acceptance bullet names the tmuxrec replay as the check". D2 and that criterion now name the per-family sequence tests as the check and narrow the replay to the session start, stop, paste and status path.
- These are history lines, but nothing in the log marks them as superseded: its "Review rounds" section still reads "_No rounds yet._".

I created no throwaway repository.

Tool calls:
- One grep of `internal/reedcli/smoke_resume_test.go` for `Chdir` and its test functions, and of both `doc.go` files for the deleted test names. My context did not show which test owns each `t.Chdir`, or whether either `doc.go` cites the deleted tests. Neither does.
