```yaml
lens: code-correctness
outcome: reported
```

Restating my task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input and checked the result.

**Per function or branch: the case I ran, and whether it is correct**

- `isPusherCommand` (`smoke_helpers_test.go:384`), correct in every case:
  - empty argv: the loop does not run, so it returns false.
  - `[lym loom pusher --landing]`: it matches at index 1.
  - `[sh -c "read line" loom pusher]`: it matches at index 3.
  - `[loom]`, shorter than the verb: false.
- `waitForFixtureProcessesToExit`, pusher branch (`smoke_helpers_test.go:417-422`):
  - A pusher present from the first scan: it is killed at once and marked. The next scan finds it gone and the cleanup returns. Correct.
  - Kill fails silently: the pusher stays marked and is never retried. After the patience the post-deadline loop skips it and the test fails with an error. That matches the doc's "only processes left are ones it already killed". Correct.
  - A pusher first seen in the scan where the deadline has already passed, with every other process already killed: wrong (Finding 1).
- `TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce` (`fixtureprocesses_integration_linux_test.go`):
  - Plain row, `sleep 60` with 100 ms patience: killed after the patience by SIGKILL. Correct.
  - Pusher row: the argv puts `loom pusher` in `$0 $1`, and the cwd is under the fixture subtest's temp root, the same `t` the cleanup's root comes from. It is killed at once.
  - Pusher row, at-once kill removed: the cleanup waits 60 s, so the `elapsed >= patience` check fails. The row detects the regression.
  - Stdin pipe: the write end `held` closes in the row's Cleanup. That runs after the inner fixture subtest's cleanup, so `read` gets no EOF before the kill. Correct in both rows.
- `resetDiscussionState` (`discussionrecord_integration_test.go:15`), correct in every case:
  - Entry present: it is removed. Entry absent: skipped.
  - `record.dir` replaced by a file (the `blockDir` row): removed via `Lstat`.
  - A directory at `record.path` (`blockRecordWrite`) or at the stored file (`blockStoredFile`): removed by `RemoveAll`.
  - `index.lock`: removed by the row's own `t.Cleanup`.
- `TestSeedDiscussedRecord_Real` row order:
  - The failing-commit row runs before any commit. Correct.
  - `ExistingRecord` row after `DiscussedEntry`: the goal differs, so its committed content differs from the earlier row's. The support log it expects at HEAD is its own `existingLog`, not `StoredRecordSupportLog`. Correct.
- `TestApproveDiscussion_Real` rows: the done-entry row starts with no stored file because of the reset, so its "not stored, file absent" assertion is its own. Correct.
- `TestNoticeSeams_StampTheNoticesTheyPost`: each step compares `postedSubjects[before:]`, and `before` never exceeds the later length. The darn.yaml the first step writes does not feed the tapestry wire. Correct.
- `TestSubjects_FollowTheTaskAcrossAMergedParentTip`:
  - `TaskMergeBase` removes the record that `CodeSubject` wrote, then runs its three rows.
  - `DarnDepsBranchWork` rewrites the record and commits one file. Three commits are expected, and the records-side commits do not touch the code branch.
  - Correct, except that a fatal in `CodeSubject` before the record is written makes `TaskMergeBase` fail on `os.Remove`. That is a cascading failure, not a wrong pass.
- `TestWire_SeamsReadTheHubsConfigAndRecords`:
  - `StartPusher` writes nothing.
  - `DriftVerdict` asserts empty before its own records commit.
  - `Describe` writes the same full scope.
  - The config writes come last.
  - Correct.
- `TestParentPush_FlowOverOneHub`:
  - Runs one to four are each used once.
  - After step 3 deletes the ledger, the beam step's `RecordLanding` recreates the entries it asserts.
  - `land` passes the prime's branch as `ParentBranch` on the beam target, the same as before the diff.
  - Correct.
- `runsHubStartStates` with two states removed: both remaining `newRunsFixture` callers (`parentpush` and `landlocally`) ask for `one, two, three, four` worked, which is still registered. Correct.

**Findings**

1. LOW, class `design`, `internal/loomcli/smoke_helpers_test.go:417-440`. A pusher first seen in the scan where the deadline has passed is killed and marked by the at-once loop. The post-deadline loop then skips it as already killed. When every other process left was also killed earlier, `killedAnother` stays false and the cleanup fails the test with "fixture processes … still run <patience> after they were killed". The pusher was killed in that same scan and had no time to die, so this is a false failure with a misreported message.
   - Before the diff, such a process was killed, logged and given a new patience.
   - Fix: when the at-once loop kills a pusher, also set `killedAnother` and renew the deadline. Or skip the "only killed left" failure for pids killed in the current scan.
   - Evidence: `smoke_helpers_test.go:417-422` (the at-once kill marks `killed[pid]`) and `:426-439` (the post-deadline loop skips marked pids and fails when nothing new was killed).

Outside my lens: `newParentFixture` may now have no caller.

Tool calls:
1. grep of `newRunsFixture` callers and its body: my context did not show whether any remaining caller needs a removed start state.

No throwaway repositories were created.
