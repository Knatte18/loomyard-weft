```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens review of the diff, which changes only `internal/loomcli/smoke_drivingsurface_test.go`.

**Behaviours the diff adds or fixes, and the test that pins each:**

- **Each scenario's lym verbs run under their own logged-in home and state directory.** The diff changes only test code, at `internal/loomcli/smoke_drivingsurface_test.go:126-129, 152, 225, 292, 348`, and the changed test is its own subject. No production behaviour changes, and the decision record's added entry says so: "Production code is unchanged, so no red-first test can fail on the merge base". So this is not a behaviour that "broke before" in production code, and it guards no landing, data, record or run state. No further test is due.
- **Production code paths:** none changed, so nothing new needs pinning.

**Narrow tests the diff adds:** none. The diff adds no test function and no subtest. It threads an `env` parameter through `requireNoStatusStrandAfter` and the existing subtests, at `internal/loomcli/smoke_drivingsurface_test.go:131-145`.

**Loosened checks:** none. No assertion, tolerance or timeout changes, and `verbSmokeTimeout` stays at 60s (`internal/loomcli/smoke_drivingsurface_test.go:41`).

**Findings:** none.

**Tool calls:** none. My inherited context already held the diff, the whole test file, the helpers and the decision record.

**Throwaway repositories created:** none.
