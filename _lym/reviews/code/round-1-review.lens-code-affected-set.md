```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, I found what calls, reads or describes it, and checked whether the diff left any of that wrong.

**Per change, the affected set and whether it is covered**

1. **`TestFarmFlowsOnOneLiveFarm` split into `TestFarmLeaseFlowsOnOneLiveFarm` and `TestFarmWorktreeFlowsOnOneLiveFarm`.**
   - The headers of `farmattempt_integration_linux_test.go` and `farmroute_integration_linux_test.go` now say "the lease flows". Both are right: the attempt and route rows run in the lease test (farmrun_integration_linux_test.go:685-692). Covered.
   - The header of `farmrun_integration_linux_test.go` (lines 1-8) describes the split. Covered.
   - The old name still appears only in `docs/research/**` measurement reports (`farm-build-store-timing.md:57`, both 2026-12 reports and `calls.tsv`). Those record past runs and are exempt. Covered.
   - A search of the whole tree outside `.lym`, `_lym` and `.scratch` found no budget entry, keep marker, `docs/benchmarks` report, stencil or gate.yaml that names the old test. Covered.
   - The tiers each new test declares match the flows it runs: tier8 and tier9 in the lease test, tier4 to tier7 in the worktree test. tier6 in the fallback rows comes from a `tierRun` built in code (farmroute_integration_linux_test.go:371-374), not from config. Covered.
2. **`treeBound` now serves asks in order, through tickets, and logs long waits.**
   - Callers: `holdHeavyTree` alone. Its doc comment and `treeBound`'s were updated. Covered.
   - No test asserts the bound's order or its log line. Nothing else to update.
3. **Weights rescaled (`heavyTreeUnits` 12, light 1, gate 2, farm 4) and `lightTreeUnits` added.**
   - Call sites: all 11 `holdHeavyTree` sites listed in the reading manifest.
   - Two new comments now name the wrong count. See finding 1. Not covered.
   - `startGate` (test_integration_test.go:400) still takes `gateTreeUnits` for every gate call, while the constant's doc gives stand-in gate calls `lightTreeUnits`. See finding 2. Partly covered.
4. **Whole-flow holds in `newScopesHub`, `newScenarioHub`, `newDetachRig` and `TestGateRunner`.**
   - The nested holds (startGate at test_integration_test.go:400, the scopes step at scopes_integration_test.go:874, startCappedGate and cardCall through startGate) are skipped by the holders-prefix rule. The removed per-step hold in `startRunner` has no other caller. Covered.
   - The comments' unit count is wrong. See finding 1.
5. **Research preamble and index outcome (`report.md:8-12`, `README.md:455`).**
   - PATTERN-research-preamble needs the status to stay `open` and the index outcome to open with "open;". Both hold. Covered.
6. **Commit messages.** No commit in the range has a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for these changes. No declared PATTERN changes are listed in the directive. Covered.

**Findings**

1. **LOW · consistency** · `internal/gatecli/test_integration_test.go:706` and `internal/gatecli/scopes_integration_test.go:101`
   - **Summary:** the new comments say the flow "holds their one unit throughout", but the next line holds `gateTreeUnits`, which is 2 (`heavytree_test.go:22`).
   - **How it happened:** the comment came in with commit `3a1e6d108`, when the gate weight was 1, and commit `69860393c` rescaled the weight without updating it.
   - **Fix:** drop the count ("so the flow holds their units throughout") or name the weight.
2. **LOW · consistency** · `internal/gatecli/heavytree_test.go:15-18` against `internal/gatecli/test_integration_test.go:400`
   - **Summary:** the constant's doc says gate calls of stand-in tier commands take `lightTreeUnits`. `startGate`, the helper that starts every stand-in gate call, still takes `gateTreeUnits` unless an enclosing test already holds units.
   - **Where it shows:** a caller outside the rigs, such as the gate at test_integration_test.go:526 or 833, pays the building weight for a stand-in call. The weighting rule documented at the definition and the helper that applies it disagree.
   - **Fix:** make `startGate` take `lightTreeUnits` when `!run.realGo`, or narrow the constant's doc to the rigs that hold light units.

No throwaway repositories were created.

Tool calls:
- grep of `startGate` and `startCappedGate` callers, the detach tests' holds, and the unit-count comments, to map which call sites take which weight; the manifest did not list the callers of these helpers.
- grep mapping each `startGate` call line to its enclosing test function, to confirm which stand-in gate calls sit outside a rig that holds units.
