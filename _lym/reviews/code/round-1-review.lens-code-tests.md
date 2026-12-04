```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds, the test that would fail if it broke.

**Critical behaviour → the test that pins it**
1. A pre-verified pass with an unmoved parent lands with no verify under the lock (the `checkGate` shortcut and `preVerifiedStands`). Pinned by `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`, row "an unmoved parent lands on the pre-verify's pass", which wants verifies `{false}`. The fake verify counts every call (`internal/landingshed/verifygate_test.go:71`), so dropping the shortcut adds a locked verify and fails the row.
2. A parent that moved after the pre-verify is verified again under the lock. Pinned by the row "a parent that moved during the wait is gated under the lock", which wants `{false, true}`.
3. A pre-verify failure runs the fixer with no lock held, and the fixed head goes through the lock-free merge and the pre-verify again (`again=true`). Pinned by the row "a failure is fixed and gated again before the lock", which wants verifies `{false,false,false}` and fixer turns `{false}`.
4. A task head that moved between the pre-verify's pass and the locked pass, with the parent unmoved, must be gated again rather than landed on the pass. This is the `head == fz.preVerified.taskHead` check in `checkGate` and the task-head check in `preVerifiedStands`. **No test pins it.**
5. A negative `gate.farm.slots` is refused. This is boundary validation rather than a critical behaviour. A `TestLoadConfig` row covers it anyway.
6. `gate.farm.slots` reaching the start script and the server. A wrong count lands no wrong code, loses no data and corrupts no record or run state, so it is not critical and a missing test is no finding.

**Findings**

- **MEDIUM**, design. Location: `internal/landingshed/finalize_preverify.go:845-853` (`checkGate`) and `:825-840` (`preVerifiedStands`).
  - Summary: no test pins that a task head which moved after the pre-verify passed is gated again under the lock. Dropping either head comparison lets the run land a tree no gate saw.
  - Evidence: the test's rows (`internal/landingshed/finalize_preverify_test.go`, the table in `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`) move only the parent or the fixed head. In row 3 the head moves before `preVerify` resets `fz.preVerified`, so neither head check is ever reached with a stale pass. Something can move the head between the pre-verify and the lock: `finalize.go:603-606` says the owner checks' run-scope reconcile can fast-forward the task branch.
  - Fix: add one row to the same table where the task head moves while the run waits for the lock, wanting verifies `{false, true}`.

- **LOW**, consistency. Location: `internal/landingshed/finalize_preverify_test.go`, `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`.
  - Summary: these are narrow rows that the existing broad `TestFinalize_MergesWithNoLockAndGatesUnderTheLock` could hold.
  - Evidence: that test (`internal/landingshed/finalize_unlocked_test.go:52`) already drives the same fixture, `ReadParentTips`, `preMergeHeadSHA`, a real lock store and the same `lockAtVerify` probe. Its only obstacle is that `lockAtVerify` is hardwired to `want := []bool{true}`. The new test also adds `upToDateResolver`, which plays the same part as the existing `tipRecordingResolver`.
  - Fix: fold the three scenarios into `TestFinalize_MergesWithNoLockAndGatesUnderTheLock`. Each row would carry a `wantLockAtVerify` and `wantLockAtTurn` field, plus a field for another lock holder.

I created no throwaway repository.

Tool calls:
1. grep for the gate fixture's `onVerify`, `scriptGate` and `checkResult`, to see how the fake verify records calls. My context lacked the fixture.
2. Read `finalize_unlocked_test.go:60-160` and `verifygate.go` `checkResult`. My context lacked the neighbouring test that the new one may duplicate.
3. grep for the test names in `finalize_unlocked_test.go` and the fake's `verifyCalls`. This confirmed that every verify call is counted, so row 1 pins the shortcut.
