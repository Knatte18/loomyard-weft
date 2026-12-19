```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each name, file or behaviour a card changes, I listed what reads or asserts it and which card covers that.

**Per change, the set found and the cards that cover it**
- **Card 12, removing `landedRun` and `landedRunWith` (`timing_test.go:70,76`).** Callers: `TestComputeTiming` (many rows), `stopRun` (`timing_test.go:171`), `tapestryRun` (`cost_test.go:79`), `TestComputeCostPerRun` (`cost_test.go:492,497`) and `TestCompute_Weeks` (`weeks_test.go:155`). Card 12's Edit list covers all of them. `landedRun` in `internal/dobbyengine/leftover_test.go` is a separate function in another package and is not affected. Held.
- **Card 12, moving `world.wakeRun`, `motifRun` and `world.exactRun` into `fake_test.go`.** These are moves within one package, so no caller changes. Held.
- **Card 13, the `//testtiming:keep` reason at `landings_test.go:576`, which names `TestComputeTiming_WalksTheRecordsBranchOnce`.** Card 13 edits `TestLandingJoiner_HoldsNoParsedBoard`. Held.
- **Cards 4, 5, 8, 9, 10, 11 and 13, removing tests and files.** I searched `internal/`, `cmd/`, `pattern/`, `PATTERN.md` and `docs/`, leaving out research and benchmarks, for every deleted test name and every removed file name. Every hit is the deleted test's own doc comment or the removed file's own header. `pattern/`, `PATTERN.md` and the `doc.go` files of gatecli, gatecore and reportengine name none of them. Held, D8 included.
- **Card 1, rig names and the shape of rig files.** No `doc.go`, `pattern/` file or `cmd/` file names `scopesHub`, `detachRig`, `scenarioHub`, `newFarmRig`, `farm_integration_linux_test.go`, `farmrun_integration_linux_test.go`, `rig_test.go` or `fake_test.go`. Held.
- **Cards 3, 6, 7, 10, 11 and 14, editing tests that may be named elsewhere** (`TestGateTest_ScopeFlows`, `TestGateRedFirst`, `TestGreenRunRecordPass`, `TestGateTest_PackageBudget`, `TestFallbacksOverAScriptedFarm`, `TestCounters`, `TestFarmBar`, `TestGateLoadRefusal_…`, `TestComputeTiming`, `TestComputeFixers`, `TestRenderMarkdown`, `TestRenderTimingMarkdown`). No doc or pattern text outside the test files names them. Held.
- **Card 2, extracting the share rules from `shareUnderTierFilter` and `narrowTiersByDir`.** The only caller of `shareUnderTierFilter` is `scope.go:807`; `narrowTiersByDir`'s is `scope.go:747`. The only test that reaches them is the dotnet step of `TestGateTest_ScopeFlows` (`scopes_integration_test.go:796-804`), which card 2 keeps. Held.
- **Card 10, deleting `TestAnOwnUserRunnerTakesRunsOverThePeerLink` from `farmlink_integration_linux_test.go`.** That file still holds `requireSubordinateIDs` (line 46), which the merged test uses, and its header (line 1) describes the deleted test. Card 10 does not say whether the file stays, what its header becomes, or whether the helper moves. Partly covered.

**Findings**
1. **LOW, consistency, `_lym/plan/10-farm-tier1-flows.md`.** Card 10 moves the own-user test body into `farmpeerlink_integration_linux_test.go` but leaves `farmlink_integration_linux_test.go` unaccounted for. After the card, that file holds only `requireSubordinateIDs`, and its header still describes "the relay an own-user runner reaches a sender's hub through", a test that is no longer there. This goes against D8's rule that text naming or describing a removed test follows the cut. Evidence: `internal/gatecli/farmlink_integration_linux_test.go:1`, `:46` and `:65`. Fix: card 10 moves `requireSubordinateIDs` into `farmpeerlink_integration_linux_test.go` and removes the emptied file, or names the file's new header.

Tool calls:
1. A grep over the repository for every name and file the cards remove, to find files outside the pre-read that name them.
2. The same grep with the definition lines filtered out, to see each line that refers to a removed name.
3. An awk and grep over `reportengine`, to find which functions enclose the `landedRun` calls and check card 12's caller list.
4. A grep of `pattern/`, `PATTERN.md`, the `doc.go` files, `cmd/` and `docs/` for rig and edited-test names, which the pre-read had not searched.

I created no throwaway repository.
