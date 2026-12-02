```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour, find the test that would fail if it broke, and look for redundant or narrow tests.

**Per critical behaviour, the test that pins it:**
1. **Farm runs take `SHELL=/bin/bash`** (`internal/farmserve/runner.go:36`). This broke before: `TestStatus_ReportsOwnWindowStrandsFromTheSessionListing` failed on the farm.
   - Pinned by `TestRunnerMode`/`ACommandGetsTheRunsEnvironmentOverTheSentOne` (`internal/farmserve/runner_integration_linux_test.go:238`).
   - The expected value is the literal `"/bin/bash"`, not the constant.
2. **`CapProcessMemory` returns an error wrapping both `ErrMemoryCap` and `ErrNoUserBus`, and spawns nothing, where the environment names no user bus** (`internal/proc/processscope_linux.go:51-53`).
   - Pinned by the `NoUserBus` row of `TestCapProcessMemory_AHostThatCannotReachTheUserManagerIsACapError` (`internal/proc/processscope_state_linux_test.go:86`).
   - The `NoBusctlOnPath` row keeps the base test's assertions: `ErrMemoryCap` plus `"is not on PATH"`. It sets a non-empty `XDG_RUNTIME_DIR` so the early return cannot hide that case. No assertion was loosened.
3. **Reed logs the no-user-bus cap failure at Info, and every other cap failure stays at Warn** (`internal/reedengine/panememory.go:52-57`). This broke before: a JSON verb's stderr carried the warning.
   - Pinned by the `TheHostHasNoUserBus` row (`INFO`) and the four `WARN` rows of `TestLaunchStrandLocked_APaneThatCannotBeCappedStillLaunches` (`internal/reedengine/panememory_test.go:58-62`). The level assertion is at `:107`.
   - The rows drive the real `proc.CapProcessMemory` through the engine's `capMemory` seam (`internal/reedengine/lock.go:135`). If proc stopped wrapping `ErrNoUserBus`, the reed row would fail too.
   - No row spawns a process: the no-bus row returns early, and the empty-PATH row fails its `LookPath`. The tier0 rule holds.
4. **The two driver launch tests read a fixture account instead of the host's registry** (`internal/loomcli/smoke_helpers_test.go:67-78`).
   - This changes only test fixtures, not production behaviour, so no further pin is needed. Both tests are their own check on a host that registers no accounts.

**Narrow tests:** none. The proc change merges its two causes into one table test. The reed change adds a row and a column to the existing table and leaves the test count unchanged.

**Findings:** none.

**Considered and rejected:**
- *The proc `NoUserBus` row duplicates the reed `TheHostHasNoUserBus` row.* Rejected. The proc row pins proc's own public contract (`errors.Is(err, proc.ErrNoUserBus)` at `processscope_state_linux_test.go:97`) in the module that owns it. The reed row pins reed's level choice. Each would be needed if the other module's behaviour changed.
- *The reed row takes its expected cause from `proc.ErrNoUserBus.Error()` (`panememory_test.go:62`), which is tautological.* Rejected. It names a sentinel's text rather than recomputing a result the way the code does, and it matches the base row's existing `proc.ErrMemoryCap.Error()` convention.
- *Nothing checks that the loomcli tests stay hermetic on a machine that has accounts.* Rejected. This is test-fixture behaviour, and a break lands no wrong code, loses no data and corrupts no record.

Tool calls: none. Throwaway repositories created: none.
