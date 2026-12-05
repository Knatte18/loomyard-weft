```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds, find the test that would fail if it broke, and flag narrow tests that one broad test could hold.

**Per critical behaviour, the test that pins it:**
1. **Spec refuses a negative `ContextCap`:** pinned by `TestSpec_Validate`'s row "negative context cap rejected" (`internal/shuttleengine/spec_test.go:103-108`).
2. **Claude writes the cap as `autoCompactWindow` and leaves the key out at zero:** pinned by `TestPrepare_ContextCapReachesSettings` rows `NoCap` and `CapAtTheFloor` (`internal/shuttleengine/claudeengine/settings_test.go:907-957`). `TestBuildSettings_MatchesGolden` (`settings_test.go:1230`) also pins that zero leaves the document unchanged.
3. **Claude refuses a cap below 100000 before it writes anything:** pinned by `TestPrepare_ContextCapReachesSettings` row `CapBelowTheFloor`, which checks both the error and an empty run directory (`settings_test.go:217, 226-232`).
4. **Codex puts `model_auto_compact_token_limit` on the launch line when the cap is set, and leaves it off at zero:** pinned by `TestBuildLaunchCmd`. The `EveryInput` row covers the set case (`internal/shuttleengine/codexengine/command_test.go:72-73`), and the other rows run with a zero cap. The one line in `Prepare` that copies the cap onto the launch line (`codexengine.go:293`) has no test. A break there would run the session uncapped, but it lands no wrong code, loses no data and corrupts no record, so it does not meet the critical bar and is no finding.
5. **`PiecerSpec` sets a 100000 cap:** pinned by the `TestPiecer_RunNotice` assertion against the literal 100000 (`internal/dobbyengine/piecer_test.go:153-155`). The expected value is a literal, not the constant, so the assertion is not tautological.

**Findings:**
- **LOW · consistency** · `internal/shuttleengine/claudeengine/settings_test.go:905-957`
  - **Summary:** `TestPrepare_ContextCapReachesSettings` is a narrow new test with the same shape as `TestPrepare_AdvisorReachesSettings` (`settings_test.go:869-906`). Both run `Prepare` on a spec field and read one key from `settings.json`, present or absent. One table test of spec fields reaching `settings.json` could hold both, with advisor and cap columns plus a `wantErr` column for the floor refusal.
  - **Evidence:** `settings_test.go:869-906`, and the added test at `settings_test.go:907-957` in diff piece `003-internal-shuttleengine-claudeengine.diff`.

**Tool calls:** none. My inherited context already held everything this lens needed. I created no throwaway repositories.
