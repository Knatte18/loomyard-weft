```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. **A clean re-check of a session that has not returned starts a new window at `CheckedAt`.** A file the resumed judge run changes is dated from that check, not from `OpenedAt`.
   - Pinned by `TestDriftVerify/AResumedRunsWindowStartsAtTheCheckThatFoundNothing` (`internal/driftengine/verify_test.go:1897-1934`).
   - I ran the sequence step by step:
     - The first call opens the session at `opened` and halts on a.go.
     - The second call sets the clock to +30m. `settleOpenSession` → `changedSince(..., false)` finds no change, so `recordGuardHalt` writes `CheckedAt` as +30m and clears the halt (`verify.go:778-779`).
     - The resumed judge then writes b.go dated +10m and c.go dated +30m.
     - `judgeSessionChanged` reads the persisted mark, and `changeTime` returns the "before the guard check" wording for b.go and the window from `resumed` for c.go.
   - What each break would do to the test:
     - `CheckedAt` not persisted (`verify.go:803`), or the `!returned` case dropped: b.go reads "inside the judge session's window from &lt;opened&gt;…", and both fragments fail.
     - `changeTime` ignoring `CheckedAt`: both fragments fail.
     - The c.go fragment fails if `windowStart` is not set to `CheckedAt` (`verify.go:762`).
   - The fake clock's 0.7 s fraction (`verify_test.go:219`) does not mask these breaks. `CheckedAt` is truncated to the second, so c.go, written at the same instant, is not `Before(checked)` and lands in the window as the test expects.
   - The behaviour broke before (issue #374), so its own subtest inside the broad `TestDriftVerify` is justified under PATTERN-test-speed. It is not redundant with `AResumeNamesWhatStillDiffersWhatWasRestoredAndWhenEachFileChanged`, which never runs a judge after a clean re-check.
2. **The mark holds no `CheckedAt` from an earlier session.** `closeJudgeSession` (`verify.go:438`) and `openJudgeSession` (`verify.go:590`) each assign a whole new `SessionMark`.
   - No test drives this case, but it is not critical. A stale value would change only the wording of a halt that still fires: no wrong code lands, no data is lost and no record is corrupted. So it is no finding.
3. **The guard still halts on every change after a resume.** The diff changes only the wording; the halt decision is unchanged.
   - Pinned by the existing `AResumeNamesWhatStillDiffers…` and `AResumeOverASessionThatNeverReturnedNamesWhatWasRestored` subtests, and by the new subtest's `requireStuck` on its second call.

**Findings**

None.

**Tool calls**

None. My inherited context already held the test, its fixture (`newVerifyFixture`, `call`, `requireStuck`) and the code paths it exercises.
