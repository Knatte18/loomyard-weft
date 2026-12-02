```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens — trace each change in the diff to the board entry's goal points.

**Decisions** (the `## Goal` board entry; the record has no `Added after Discussion` entries):
- G1: deletion-only cuts. Merge narrow tests into broad ones and drop single-corner tests in each package over one minute.
- G2: start with `internal/gatecli`'s farm integration tests.
- G3: then `internal/loomcli`.
- G4: leave `internal/fabricengine` to the Sketch.
- G5: bundle packages by module into tasks, so no two parallel tasks change one package.

**Changes → decision**
- C1 `farmattempt_integration_linux_test.go`: drops the drain, go-test and low-space rows. Removes `drain`, `goTest`, `beforeRun`, `delay`, `transferDelay`, the second farm and its `holdHeavyTree` call. Traces to G1 and G2.
- C2 `farmroute_integration_linux_test.go`: drops the refused-lease, unsendable-tree and single-shortage rows, with their `serverFlags`, `setup` and `refused` fields. Traces to G1 and G2.
- C3 `farmmodules_integration_linux_test.go`: drops `AModuleTheCallerHoldsIsSent` and `copyProxyModule`, and changes the download subtest's sums to `twoSums`. Traces to G1 and G2.
- C4 `farmrun_integration_linux_test.go` (lines 362–398): folds `TestFarmRunPassIsCarried` into the stalled-client test, now renamed. Traces to G1 and G2.
- C5 `farmrun_integration_linux_test.go` (lines 489–601): folds `TestFarmWaitMovesToThisMachineWhenItsSlotFrees` and `startCallWaitingOnTheFarm` into the status test, now renamed, and moves `gateCall` above it. Traces to G1 and G2.
- C6 `farmrun_integration_linux_test.go` (lines 337–343): `TestBlocksOnTheFarm` swaps its local `call` struct for the shared `gateCall`. C5 does not force this, since `gateCall` already existed at the base. It is a small test-code dedup inside the package G2 targets, so it traces only loosely to G1.
- C7 `smoke_starttail_test.go`: deleted. Its checks fold into `smoke_driverstrand_test.go` (no operator strand, `$TMUX` with clients unchanged and an ok envelope, `reedAttachedClients` moved) and into `smoke_test.go`'s lifecycle strand step (watchdog). Traces to G1 and G3.
- C8 `smoke_test.go`: drops `TestSmokeRunStandalone` and the `context` import. Traces to G1 and G3.
- C9 `smoke_bootstrapwiring_test.go`: drops the wrong-parent subtest and its doc lines. Traces to G1 and G3.
- C10 `start_watchdog_test.go`: comment repointed from the deleted file to the lifecycle test. Forced by C7.
- C11 commit 20b9148ad: re-breaks the comments C7 added. Forced by C7.

**Decision → changes**
- G1: C1–C9.
- G2: C1–C6.
- G3: C7–C9, with C10 and C11 forced.
- G4: none needed. The diffstat touches only `internal/gatecli` and `internal/loomcli`, so no `fabricengine` change lands, as the goal asks.
- G5: none expected. It is a rule for splitting the work into tasks, not a code change. The diff changes only its two packages, which fits it.

**Findings**
1. NIT, class `scope`. Location: `internal/gatecli/farmrun_integration_linux_test.go:337-343`. `TestBlocksOnTheFarm` swaps its local `call` type for `gateCall`, a refactor that deletes no test and folds none. Evidence: diff piece 001, lines 324–334. `gateCall` existed at the base (piece 001, removed lines 463–468), so C5 does not force the swap. It is harmless and shrinks the test code, but G1's deletion-only work does not ask for it.

No other unrequested scope and no unbuilt decision. Every hunk is in a `_test.go` file of the two packages the Idea names, and nothing changes production code or another package (diffstat in context).

Tool calls: none. Throwaway repositories created: none.
