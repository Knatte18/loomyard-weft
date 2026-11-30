```yaml
lens: code-tests
outcome: reported
```

Restating my task: I own the code-tests lens. For each behaviour the diff adds or changes, I name the test that pins it, or "none".

**Per-behaviour list**
- **Every scope `scopeArgs` builds sets `CPUWeight=1`** (`memorycap_linux.go:128-134`). Pinned by the `ACappedRunHoldsItsCap` row of `TestRunScopedVia_TheScopeHoldsALowCPUWeightAndItsMemoryLimit` (`memorycap_linux_test.go:110`). It is skipped where the cpu controller is not handed to scopes.
- **Limit 0 gives the scope the caller's own `memory.max`** (`runScopedPlatform`, `ownMemoryMax`). Pinned by the `ARunWithNoCapKeepsTheCallersCgroupLimit` row (`memorycap_linux_test.go:273`).
- **Limit 0 takes the `"max"` start-script check** (`memorycap_linux.go:219-223`). Pinned by the same row only on a host whose own cgroup reads `max`. Which branch runs depends on the host, so that is not a finding.
- **Limit 0 with a stripped environment starts in place** (`namesUserBus`). Pinned indirectly: the existing `PATH`-only uncapped tier tests (`tierrun_test.go`, `copies_test.go`, `tierrun_spawn_test.go`, others) would turn into refusals if the check failed.
- **Limit 0 with no scope starter starts in place.** Not pinned on a scope-capable host. That is the host-dependent half of the same fallback, so it is not a separate finding.
- **The tier shell and the build shell run in the low-weight scope that carries the cap** (`runTiedChild`, `build.go:51`). Pinned by `TestUncappedTierAndBuildShellsRunInALowCPUWeightScopeThatKeepsTheSessionsCap`, rows `ATiersShell` and `TheBuildsShell`.
- **`RunScopedVia` keeps the old capped behaviour: start through its start func, tree kill, outside SIGKILL.** Pinned by `TestRunScopedVia_StartsThroughItsStartAndReportsAChildKilledAtTheCap` and `TestRunScopedVia_ASigkillFromOutsideIsNoKillAtTheCap`, which were only renamed.
- **The capped-tier refusal still routes through `tierMemoryCapRefusal` when `MemoryMB > 0`.** Pinned by `TestRunTierMemoryCapThatCannotBeSetRefusesWithItsWayForward`.
- **A tier with no `memory_mb` whose scope fails to start is refused through `scopeStartRefusal`** (`tierrun.go:676-678`). None.
- **A build whose scope fails to start is refused through `scopeStartRefusal`** (`build.go:54-56`). None.
- **`capKilled` is forced false for a kill at the carried cap** (`child.go:93`). None.
- **On Windows, limit 0 starts in place** (`memorycap_windows.go:382-388`). None.

**Findings**

1. MEDIUM, class `design`
   - Location: `internal/gatecli/tierrun.go:676` and `internal/gatecli/build.go:54`.
   - Summary: the new refusal for an uncapped tier or build whose scope does not start has no test that reaches it and asserts its message.
   - It is a new refusal with a way forward, added on both the tier route and the build route.
   - A test can reach it the way `TestRunTierMemoryCapThatCannotBeSetRefusesWithItsWayForward` does: an environment naming a user bus that does not exist, such as a bogus `DBUS_SESSION_BUS_ADDRESS` plus `PATH`, so `namesUserBus` passes and systemd-run fails.
   - Evidence: `tierrun.go:676-678` and `build.go:54-56`. A grep for "did not start in a scope" and `scopeStartRefusal` in the `_test.go` files finds nothing.

2. MEDIUM, class `design`
   - Location: `internal/gatecli/child.go:93`.
   - Summary: no test pins that a kernel kill at the carried cap is not reported as a kill at the tier's own cap.
   - The rule is `capKilled = treeKilled && memoryLimit > 0`. If it broke, an uncapped tier would print `tierMemoryCapLine` with `memory_mb` 0, and nothing would catch it.
   - Evidence: `child.go:92-93` and `tierrun.go:660-661`. The only `capKilled` and `tierMemoryCapLine` tests are the capped ones, at `tierrun_memorycap_linux_test.go:160` and `tierrun_test.go:780`.

3. LOW, class `design`
   - Location: `internal/proc/memorycap_windows.go:382`.
   - Summary: Windows `runScopedPlatform` with limit 0 starting through `start` in place has no test.
   - Evidence: `memorycap_windows.go:382-388`. No Windows test file in the diff covers it.

**Tool calls**
- grep of the `_test.go` files for `scopeStartRefusal`, `namesUserBus`, `ownMemoryMax`, `CPUWeight`, `capKilled` and `tierMemoryCapLine`: to find which tests cover these, which the manifest did not list.
- grep for `PATH`-only-environment tests in `gatecli` and `proc`: to confirm the stripped-environment fallback is exercised, which the manifest did not show.
