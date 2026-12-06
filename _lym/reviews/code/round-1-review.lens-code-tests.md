```yaml
lens: code-tests
outcome: reported
```

Task: own the code-tests lens. For each behaviour the diff adds or fixes, name the test that would catch its break, and flag narrow or redundant tests.

**Per critical behaviour, the test that pins it**

1. **When the fallback start also fails, `startInNamespaces` returns an error that names and wraps both starts' errors.** This is the fixed behaviour, and it broke before.
   - Pinned by the `AFailedFallbackNamesBothErrors` row of `TestStartInNamespaces` (`internal/farmserve/launch_test.go:39-45`).
   - The row checks the exact text against a literal and checks `errors.Is` against both `nestedErr` and `serverErr`.
   - Against the old code it fails: the error would be the server error's text alone, and `errors.Is(err, nestedErr)` would be false.
2. **A nested start that succeeds, or that fails for a cause other than a refusal, is returned as is, with no second start.** This guards the success path every run takes.
   - Pinned by the `ANestedStartThatStartsIsTheOnlyStart` and `ANestedStartThatFailsForAnotherCauseIsNotRetried` rows (`launch_test.go:32-37`).
   - The success path is also covered by every farm test that starts a run.
3. **A refused nested start falls back to the server's namespace and succeeds there.**
   - Pinned by the `ARefusedNestedStartFallsBackToTheServers` row (`launch_test.go:38`).
   - It is already pinned end to end by the `ARunnerWhoseNestedUserNamespaceIsRefusedRunsInTheServers` subtest (`internal/farmserve/runsession_integration_linux_test.go:559-575`).
   - The tier0 row is a cheap corner of one pure table test, which the repository's rules allow, so it is no finding.
4. **A server with no capability and no outer user namespace passes its start probe.** The record keeps this as a passing guard.
   - Pinned by the `SeptimsSetupPassesForAServerWithNoCapability` row of `TestStartProbes` (`internal/farmserve/probe_integration_linux_test.go:103`).
   - It does not duplicate `SeptimsSetupPasses`: under `lymbin.StartFarm` the server holds CAP_SYS_ADMIN and CAP_NET_ADMIN, so the fallback succeeds and would hide a failing nested start. The new row is the only test that reaches the nested start with no capability to fall back on.
5. **`StartFarm` behaves as before after the `startFarmProcess` refactor:** the same attributes, cleanup and failure message.
   - Pinned by every existing caller of `lymbin.StartFarm`, for example the `farmlisten`, `gatecli` and `farmserve` integration tests.
   - The refactor moves no assertion and loosens none.

**Narrow-test check**

`TestStartInNamespaces` is one table test with four rows, and the probe case is one row added to the existing `TestStartProbes`. No narrow test that one broad test could hold.

**Findings**

None.

Outside my lens, for the handler: the no-capability probe row assumes a host whose unprivileged user namespaces carry capabilities. Under Ubuntu's AppArmor restriction of unprivileged user namespaces, it would fail where `StartFarm`'s rows might still pass. The summary names that restriction as septim's plausible cause.

Tool calls:
- grep of the tests for `max_user_namespaces` and the fallback's text, to find whether an existing test already forces the fallback. The manifest did not cover the fallback's existing test coverage.
- Read of `runsession_integration_linux_test.go:535-600`, to confirm what the subtest that forces the fallback asserts. That file is outside the manifest.

Throwaway repositories created: none.
