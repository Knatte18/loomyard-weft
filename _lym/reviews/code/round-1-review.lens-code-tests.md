```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would fail if it broke.

**Critical behaviours and the tests that pin them:**

1. **The resume's own start sweep keeps the directory named by `Spec.ResumeRunDir`.** Pinned by `TestRunner_Start_SweepKeepsTheResumedRunDir` (`internal/shuttleengine/run_test.go:1137`).
   - Without the keep, the test fails. The seeded resumed directory's `run.json` has an empty outcome, so the "stopped and resumable" keep does not apply. Its strand `strand-gone` is not in the empty reed state, and it is 10 minutes old, the same age as the orphan the test asserts is swept.
   - The test reaches the sweep through `Runner.Start`, so it also pins the `spec.ResumeRunDir` wiring in `run.go:676`.
2. **`resumeOrch` names the recorded `State.RunDir` as `ResumeRunDir`, and a fresh launch names none.** Pinned by `TestStart_ResumesTheRecordedSession` (`internal/orchcli/start_test.go:1654-1660`), which compares against the literal `/runs/recorded`.
3. **Every launch records its run directory in the orch state.** Pinned by the same test (`start_test.go:1703`, `st.RunDir != "/runs/launched"`). This covers the resume, fresh and no-transcript-fallback rows of `relaunchStrand`.
4. **`adoptStrand` clears `RunDir`.** No test pins it; the adopt test at `start_test.go:776` asserts only the strand and the session id. If this broke, a later resume would read another launch's account record and run on a different account. That loses no data and corrupts no record, so it does not count as critical, and a missing test for one case is no finding.
5. **The second resume after a `SessionHeldError` keeps `ResumeRunDir`.** No test; the held-session test at `start_test.go:1811` does not check the spec's run directory. The spec is reused as-is, so this is one branch and not critical: no finding.

**Narrow-test check:** The new `TestRunner_Start_SweepKeepsTheResumedRunDir` covers a behaviour that neither `TestSweepOrphans_AgeGuardAndLiveGuid` nor `TestRunner_Start_SweepSkipsEntirelyWithoutReedState` covers. It also pins the Start-level wiring, which a row in the unit test of `sweepOrphans` could not. It is not a narrow duplicate. The orchcli changes add assertions to the existing table test rather than new tests.

**Findings:** none.

Tool calls:
- One `grep` of `internal/orchcli/start_test.go` for `SessionID`/`RunDir` assertions and of the shuttleengine sweep test names. My context lacked the adopt-path and held-session assertions, and the list of existing sweep tests to check for redundancy.

I created no throwaway repositories.
