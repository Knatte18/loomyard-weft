```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, list what reads or describes it, and whether the diff leaves it right.

**Per change: what reads or describes it, and whether it is covered**

1. `TestRunFarmAttempt` loses the drain rows, the `goTest` rows and the low-free-space row; the `drain` and `goTest` helpers, `hookedTree.delay`, `beforeRun` and `holdHeavyTree(2*farmTreeUnits)` go with them.
   - The helpers have no other callers, and `go vet` on both packages is clean.
   - `hookedTree.after` is still used by the cancel row (`farmattempt_integration_linux_test.go:208`).
   - `newFarmRig` still holds `farmTreeUnits` (`farmrun_integration_linux_test.go:98`).
   - The file header (`farmattempt_integration_linux_test.go:1-2`) is still accurate.
   - Covered.
2. `TestRunFarmFallsBackAndRerunsLocally` loses the `serverFlags`, `setup` and `refused` fields and three rows.
   - The `shortage` constant is still used by the double-shortage row.
   - `recordingLease` is still used.
   - The header (`farmroute_integration_linux_test.go:1-2`) is still accurate.
   - Covered.
3. `TestUses` drops `copyProxyModule` and the caller-holds subtest.
   - No other references, and `proxyVersion` and `oneSums` are still used (`farmmodules_integration_linux_test.go:101,159`).
   - Covered.
4. The renames and merges `TestFarmRunStalledClientIsCancelled` and `TestFarmRunPassIsCarried` → `TestFarmRunCancelsAStalledClientAndCarriesAPass`; `TestFarmStatusShowsHostsAndDownReason` and `TestFarmWaitMovesToThisMachineWhenItsSlotFrees` → `TestFarmStatusShowsAWaitThatMovesToThisMachineAndTheDownReason`; `startCallWaitingOnTheFarm` removed; `gateCall` moved and reused.
   - A repo-wide grep finds no reference to the old names.
   - Only two measurement reports still name removed tests: `docs/benchmarks/test-redundancy.md:1469` and `docs/research/gate/septim-gate-bench.md:130`. Neither is a finding, since measurement reports are allowed to go stale.
   - Covered.
5. `smoke_starttail_test.go` is deleted; `reedAttachedClients` moves to `smoke_driverstrand_test.go`.
   - The only other mention was in `start_watchdog_test.go:9`, and the diff updates it.
   - The driverstrand file header and the test's doc comment are updated (`smoke_driverstrand_test.go:9-11,171-174`).
   - Covered.
6. `TestSmokeRunStandalone` is dropped, along with the `context` import.
   - Its helpers (`poisonStatusFile`, `killGoDriver`, `waitRunLockFree`, `waitForCurrentProducer`, `seedGoDriverRun`) still have callers (`smoke_test.go:100,379,380,602`; `smoke_recordseedresume_test.go:105`).
   - The `smoke_test.go` header (lines 1-26) never named the dropped test.
   - Covered.
7. The wrong-parent subtest is dropped from `TestSmokeStepBootstrapWiring`, and its doc lines are removed (`smoke_bootstrapwiring_test.go:45-48`).
   - The imports are still used, since vet is clean.
   - Covered.
8. The watchdog check is added to the lifecycle strand step; the step's name and comment are updated (`smoke_test.go:467-472`).
   - Covered.
9. Rule documents.
   - No `PATTERN.md` or `pattern/` change is declared, so nothing has to land.
   - `PATTERN-test-speed` § "Test economy" licenses folding and dropping tests.
   - No stencil is touched.
   - No commit carries a `Pattern-Departure:` trailer, and none is needed, since nothing departs from a pattern.
   - Covered.

**Findings**

- **LOW, consistency, commit `c512a4160` message.** The message says "Drop the farm attempt rows other farm tests cover (the drain refusals, the passing and failing go test runs …)". Two of those rows were not covered elsewhere:
  - The only remaining drain refusal is the lease-time one (`farmrun_integration_linux_test.go:451`). A drain refusal after the tree was sent, or before the run started, now has no test.
  - The passing row's `TransferSec` and `WallSec` assertions have no test left. `farmattempt.go:354` sets `TransferSec`, and a grep finds no other test asserting it.
- **LOW, consistency, commit `ce721052d` message.** The message says the wrong-parent subtest is dropped because the pre-bootstrap smoke test "also drives" it. That test only checks that the refusal message names the way forward (`smoke_prebootstrap_integration_test.go:335-341`). Nothing now follows that way forward to check that `step` then dispatches Preflight.

**Tool calls**

1. `sed` of the file headers of `smoke_test.go`, `farmrun_integration_linux_test.go` and `farmattempt_integration_linux_test.go`, plus a grep for stale wording. My context held only the diff hunks, not the headers.
2. `sed` of the `farmroute_integration_linux_test.go` header and its row-type preamble, plus a grep for the dropped rows' wording. Same reason: the header and helpers were not in context.

I created no throwaway repositories.
