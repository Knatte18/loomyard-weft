```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or fixes that broke before or guards something critical, name the test that pins it.

Per behaviour, the test that pins it:

- **`farmkit.StartOnAddressFrom` draws a new address when a bind finds it in use, up to five attempts, and stops at once on any other error.** This is test-kit behaviour, and no production code depends on it. If it broke, a test would flake or fail; it could not land wrong code, lose data or corrupt a record or run state. So it is not critical, and needing no dedicated test is no finding. It runs every time through `TestUpdate`'s two low-port subtests (`update_integration_linux_test.go:278`, `:400`) and every `StartOnFreePort` caller (`handoff_integration_linux_test.go:29`, `gatecli/farm_test.go:116`/`156`/`215`, `gatecli/pair_integration_linux_test.go:107`/`322`, `farmlisten/support_test.go:15`).
- **`StartOnFreePort` keeps its behaviour by handing `FreeAddress` to `StartOnAddressFrom`.** Pinned by the same `StartOnFreePort` callers listed above. Not critical.
- **`addressBelowEphemeralPorts` now takes `testing.TB`.** Only the signature changed. It is used at `update_integration_linux_test.go:278` and `:400`. Not critical.
- **The CPU watchdog quits a busy `.test` binary (`ACPUWatchdogQuit` row, now driving `testdata/busyspin`).** The row itself is the test that pins the production watchdog: `runner_integration_linux_test.go:443-456`, asserted at `:504-509`. It still checks that the exit code is non-zero, that the run did not time out, and that a watchdog line names `busyspin.test`. No assertion was loosened.
- **`buildTestdataCommand` builds a testdata command as a static binary.** It is a shared helper with two call sites (`runner_integration_linux_test.go:298-301`, `:493-495`). Both rows fail if the build breaks. Not critical.

Narrow tests the diff adds: none. The diff adds no test function and no table row; it changes one existing row and moves an inline build into a helper.

Findings: none.

Tool calls: none. Every file I needed was already in the inherited context. I created no throwaway repositories.
