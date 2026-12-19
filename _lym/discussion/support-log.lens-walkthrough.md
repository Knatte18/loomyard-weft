```yaml
lens: walkthrough
outcome: reported
```

Walkthrough of D1–D8 of the test-cut-reed decision record, one concrete case each.

**Findings**

1. **MEDIUM — D6 and D7 contradict each other on stale state.**
   - D6's recovery flow lists "a stale state file" as a subtest.
   - D7 deletes "the smokes of reconcile and stale state" as re-checks of reedengine rules.
   - The test this hits is `TestSmokeStaleStateFile` in `internal/reedcli/smoke_staterecovery_test.go`. Its doc says it asserts the strand is *restored*, not only that the binding is distrusted. That is a CLI-level end-to-end proof.
   - Plan is told both to keep it and to delete it. The record has to pick one: keep it as a recovery subtest and drop it from D7's list, or delete it and drop it from D6.

2. **MEDIUM — D5 family 4 folds env-mutating tests into a family the record expects to run in parallel.**
   - Case: the server-config-pins subtest. `serverconfig_integration_test.go:91` calls `t.Setenv("HOME", home)` in a test with no `t.Parallel`, and `ensuresession_integration_test.go` uses `Setenv` too.
   - Folded under a family test that calls `t.Parallel()`, the way the fabric flows are shaped (`tiergate.Require` then `t.Parallel`), `t.Setenv` in a subtest panics, because an ancestor is parallel.
   - So the end state, one broad family test, is impossible as stated. D5 needs to say which tests touch process-global state: they stay a serial test of their own, or the family test is serial. This is per PATTERN-test-speed's "Tests run in parallel" rule.

3. **MEDIUM — D6's shared hub and server cannot carry the teardown and down steps alongside the others.**
   - Case: the CLI lifecycle flow merges `TestSmokeTeardown` (whose steps "each use their own hub and server"), `TestCommand_ColdHub` and the down step.
   - D4 gives the reedcli rig "one hub-and-server start, which every tier2 flow takes". In reedcli the server key is `reedengine.ServerName(h.Path)`, so every subtest on that hub shares one server.
   - A `down` or teardown subtest kills that server under any sibling subtest still running.
   - The record needs to state whether the hub start is per flow or per subtest, and that subtests which run `down` or `kill-server` take their own hub and key, or run last and serially.

4. **MEDIUM — D8's after-figures can come out stale with no stated remedy.**
   - Case: `lym gate test --tier 2 ./internal/reedengine` at the head. If the test cache serves the binary's result, no fresh cost line is written, so `package_costs.latest` keeps the old `measured` time.
   - The acceptance check ("measured later than the head commit") then fails, and nothing in the record says how to get a fresh run.
   - The fabric measurement ran with `--no-carry … -- -count=1`. D8 should name the uncached form.
   - The before table also mixes baseline figures (tier2) with latest figures (tier1). After figures are all latest, so the tier2 before/after pairs compare a ratcheted minimum with a single run.

5. **LOW — D2 gives no shape for extracting decisions whose reads depend on earlier decisions.**
   - Case: `classifyRecordedSessionLocked` (`internal/reedengine/generation.go:201`) decides, reads `list-sessions`, decides, probes the generation only when the name is listed, then decides again.
   - A pure function "over values already read" would have to probe every time, which adds tmux calls and changes behaviour (D1 forbids that), or be split into several staged functions. D2 should allow the staged split.
   - `reviveDueLocked` is `!skip && order != nil && recordsSessionLocked()`. Its only read is the third operand, so a table for it is a trivial three-boolean table. A narrow case like this may not be worth its own table under test economy.

6. **LOW — D4 and D6 risk a tmux registration in a tier1 helper.**
   - The reedcli rig's hub-and-server start calls `tmuxkit.KillOnCleanup`. D6's tier1 window flow also needs a hub from the same rig.
   - PATTERN-test-isolation says the registration "never sits in a helper a tier1 test calls". D4 should say that the tier1 flow takes `hubforge.CopyHub` directly, not the server start.

7. **LOW — D6 does not place one tier1 test.**
   - `TestSmokeSwitchDeclinesStencilSeedPass` (tier1, real binary, asserts empty stderr) is not in D6's tier1 flow list or in D7's deletions. Plan has no instruction for it.
   - Under D7 it looks like a one-past-fault pin, so it should be listed in one or the other.

**Per decision**
- D1, rules stay in their package, case `planReconcile`: purpose met.
- D2, case `classifyRecordedSessionLocked`: purpose partly met (finding 5).
- D3, case `windowPlacementMode` over a read chain and machine mode: purpose met.
- D4, case the reedcli rig for the tier1 window flow and the tier2 lifecycle flow: purpose at risk (findings 3 and 6).
- D5, case family 4 folding server config: not met as stated (finding 2). The contract tests are kept, which is met.
- D6, case the recovery flow with stale state: contradicts D7 (finding 1). Case the lifecycle flow with teardown: finding 3. `TestSmokeCrashRecovery` does not import llmkit itself (that file's `llmkit.Claude` call is at line 204), so the fold is viable: met.
- D7, case the orphan-session critical guard kept as a recovery subtest: met. The stale-state case is finding 1.
- D8, case the tier2 reedengine after-run: at risk (finding 4).

**Tool calls**
1. Read the bodies of `classifyRecordedSessionLocked` and `reviveDueLocked`: my context had only their names.
2. Read the heads of `TestSmokeStaleStateFile` and `TestSmokeSessionReconcile`: to check what D6 and D7 each claim about them.
3. Grepped `Setenv` and `t.Parallel` in the tier2 server and boot tests: to walk D5's family 4 merge.
4. Read the head of `TestSmokeCrashRecovery` and the llmkit use in its file: to check whether D6's fold is viable.
