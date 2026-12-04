```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. Of the five critical behaviours below, four have a test that pins them; the local rerun after a farm attempt has none.

**Per critical behaviour, the test that pins it**

- **A farm request of a shared-build tier puts the build first, with its dir, its rewritten env and the summed timeout** (`internal/gatecli/farmattempt.go:173-189`, `:236-242`): `TestFarmRunRequest`, in its build case (`farmattempt_test.go:205-215`). It checks literal expected values, so it is not tautological.
- **The farm runner puts a command's own env over the run's env and under the run's settings** (`internal/farmserve/runner.go:155`): `TestRunnerMode` checks `REPLACED=command` and that the run's `HOME` still wins (`runner_integration_linux_test.go:208-248`).
- **The `env` field name of `TierCommand` on the wire** (`farmwire/runmessages.go:58-59`): `TestDecodePairing` (`pairing_test.go:188`).
- **`farmBar` lets a shared-build tier go and keeps a build-only run local** (`farmroute.go:155`): `TestFarmBar` (`farmroute_test.go:56`, `:79-87`).
- **A shared-build tier that falls back to this machine runs the build before its command** (`run.go:656`): the life-cycle check in `farmrun_integration_linux_test.go:430-433`.
- **The local rerun after a farm attempt runs the call's build first, and a failed build there blocks the tier** (`farmroute.go:373-378`): no test.
- **`runFarm` and `rerunOnFarm` pass `e.farmBuild(run)`, and the allowance uses `farmTimeout`** (`farmroute.go:251`, `:288`; `farmattempt.go:425`): no test, and none is needed. If this broke, a run that skips its build fails loudly on a fresh farm tree, or ends with no verdict and is rerun. Neither lands wrong code.
- **The removed "shared build" row in the list of runs that never try the farm** (`farmrun_integration_linux_test.go:442`): this is no loosened check. The behaviour changed on purpose, and the new assertion at lines 430-433 is at least as strict.

**Findings**

1. MEDIUM · design · `internal/gatecli/farmroute.go:373-378`
   - **Summary:** no test catches a break in the build that `rerunAfterFarm` runs before its local rerun.
   - **Why it matters:** if that build were dropped or skipped, a tier whose command runs with `--no-build` would test stale or missing build output on this machine. A rerun that passes on a stale build lets wrong code land.
   - **Fix:** add a shared-build row to the farm-rerun table in `internal/gatecli/farmroute_integration_linux_test.go`, the one whose check sits near line 302 and asserts `records[1].Rerun`. The row should assert a build record before the rerun record; a second row should assert that a failed build marks the tier blocked.
   - **Evidence:** `farmroute.go:373-378`. A grep of `internal/gatecli/*_test.go` found no test that combines a farm rerun with `SharedBuild`.

2. LOW · consistency · `internal/gatecli/farmroute_test.go:79-87`
   - **Summary:** the new subtest "a shared-build run of the build alone stays local" sits outside `TestFarmBar`'s table, though it is one more input/expected case of the same function.
   - **Fix:** add a `buildOnly bool` field to the table struct (`farmroute_test.go:26-40`), set it on the run the loop builds, and make this case a row.
   - **Evidence:** `farmroute_test.go:26-56` (the table) and `:79-87` (the separate `t.Run`).

I created no throwaway repositories.

Tool calls:
1. A grep of the gatecli tests for `rerunAfterFarm`, `SharedBuild` and rerun usage, plus a read of `TestFarmBar`'s table struct (`farmroute_test.go:20-52`). My context had neither which tests reach the local rerun nor the table's fields.
2. A grep for the tests that drive the farm route with a fake leaser or assert `Rerun`. I needed it to name the broad test that a missing rerun case belongs in.
