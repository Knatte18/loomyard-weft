```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the test that pins each**

1. A pool with nothing kept still fails a failed read; kept limits, or the last good read, carry the wait. Pinned by `TestAcquire_FailedLimitsReadFallsBackToKeptLimits` (internal/gateslot/pool_test.go:186).
2. `gate test` hands its start-time limits to the pool through `KeepLimits`. This is the #362 fix itself, and **no test pins it**.
3. `gate test` closes a refused present config with `ConfigRefusalLine`. **No test pins it**: the scenario test now tolerates the line but never asserts it.
4. `RefusalOfNewerBuild` classes newer, same, older, missing, malformed and no-board stamps correctly. Pinned by `TestRefusalOfNewerBuild` (internal/configengine/newerbuild_test.go:17).
5. `gateslot.LoadConfig` returns a `NewerBuildError` on a hub a newer build reconciled. **No test pins it**: the halt test builds the error by hand.
6. A halt on a wrapped `NewerBuildError` writes `anomaly: build-skew`. Pinned by the `ConfigRefusalOnAHubANewerBuildReconciled` row of `TestStep_ProducerErrorWritesTheHaltNoteAndNoReflection` (internal/loomcli/halt_test.go:577).
7. `verifytree` reads the refusal line as `ConfigRefused`, and the result counts as unjudged. Pinned by the "a config refusal line" row of `TestVerify_ReadsTheRunnerCrashAndTimeoutLines` (internal/verifytree/verify_crash_integration_test.go:39).
8. The landing gate reruns a config-refused call once, with or without a flaky sink, and halts on a second refusal with no fixer. Pinned by three rows of `TestVerifyGate_RerunsATestFailureOnce` (internal/landingshed/verifygate_test.go:456–467).
9. `FindConfigRefusal` finds the line and its one-line cause, and is not fooled by a crash line. Pinned by two rows of `TestWatchdogLine` (internal/gateslot/watchdogline_test.go:83–88).

Narrow tests the diff adds that one broad test could hold: none. Each new case is a row in the existing broad table of its behaviour. No tautological expectations either: labels and details are literals.

**Findings**

- **F1.** MEDIUM · design · `internal/gatecli/run.go:170`
  Nothing pins the `exe.pool.KeepLimits(cfg.Limits())` wiring, which is the fix for the bug in #362. `pool_test.go` covers the pool alone. Deleting this line reintroduces the slot-wait failure that halted Finalize, and no test fails.
  Evidence: internal/gatecli/run.go:167–171; no caller of `KeepLimits` in any test outside pool_test.go (grep).

- **F2.** MEDIUM · design · `internal/gatecli/run.go:67`
  Nothing pins the `ConfigRefusalLine` print on `loadErr`. `TestGateTest_Scenario` was changed only to read past the line (test_integration_test.go:2463–2466) and asserts neither that the line is there nor that it is absent for an absent config. Dropping the print disables the landing rerun and its no-fixer halt end to end, with every test green. A broad assertion fits in the existing refusal scenario: the config-refusal row expects a stdout line with the refusal prefix, and the other rows expect none.
  Evidence: internal/gatecli/run.go:66–69; internal/gatecli/test_integration_test.go:2461–2476.

- **F3.** MEDIUM · design · `internal/gateslot/config.go:350`
  Nothing pins `LoadConfig`'s routing through `RefusalOfNewerBuild`, on either the load arm or the decode arm (config.go:359). `TestRefusalOfNewerBuild` tests the function alone, and the loomcli row constructs `NewerBuildError` directly. If either arm stops wrapping, a newer-build halt drops back to `producer-hard-failure`, and no test notices.
  Evidence: internal/gateslot/config.go:347–360; internal/loomcli/halt_test.go:577–581.

Tool calls:
1. Read internal/gatecli/test_integration_test.go:2400–2480, and grepped the tests for `ConfigRefusal`/`KeepLimits`. The diff piece showed only the changed hunk, not whether the refusal scenario asserts the line, and the manifest held no grep of the tests for these symbols.

Throwaway repositories created: none.
