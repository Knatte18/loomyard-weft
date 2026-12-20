```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries and an empty `## Rulings`.
- G1: find the tests in `internal/verifytree` that build a repo or worktree per test or subtest, and fold them into a few ordered flows that build each once.
- G2: reuse one fixture across steps where a step resets only the state it asserts on; a failed step ends its flow.
- G3: keep every rule the deleted tests checked, as a row or a step.
- G4: change no production code beyond what a shared fixture needs.
- G5: if a fold sheds little, say so in the change description and land only what clearly cuts cost.
- G6 (Measure): state processes, git calls and top-level tests before and after. Before comes from the tier2 baseline on the farm, after from one farm call on the branch tip, with no call on this machine.

**Per change**
- C1, crash table over one `newScratch` (`verify_crash_integration_test.go:18-25`, per-row `t.Parallel`/`newScratch` removed): traces to G1 and part of G2. The failed-step rule is not built here (finding 1).
- C2, pause-hold rows over one worktree with a fresh verify directory per row, run in order, ending on the first failed row (`verify_integration_test.go:436-446`, `:603`, `:819-825`): traces to G1 and G2.
- C3, `TestVerify_DropsStrandName` becomes the first row, and its `t.Setenv` calls move to the table (`:599-602`, `:634-648`): traces to G1 and G3, since it sheds one repo build and the assertions are kept word for word.
- C4, the `dirty()` helper that cleans up its stray file (`:550-559`, used at `:663` and `:691`): forced by C2, as the reset a shared fixture needs (G2).
- C5, the `serial` field dropped and the doc comments on `pauseEnv`, `newPauseEnv` and the test rewritten (`:423-438`, `:592-598`, `:630-633`): forced by C2 and C3.

**Per decision**
- G1: C1, C2, C3. Partly built (finding 2).
- G2: C2 and C4 fully; C1 only partly (finding 1).
- G3: C3, plus C2's rows, whose assertions are unchanged.
- G4: built. The diff touches only the two `_test.go` files.
- G5: not triggered by the folds made, since they shed 85 git calls. It does bear on the folds not made (finding 2).
- G6: built. `_lym/landing/summary.md` gives 291/291/8 before and 206/206/7 after. `lym gate report` holds a tier2 baseline of 291/291 and a tier2 latest of 206/206 on host `septim`, measured at 2026-12-20T09:30:46. That is after tip `ac78a5a`, committed at 09:30:08. This machine is `Neve`, so the after call ran elsewhere, as the Measure section asks.

**Findings**

1. MEDIUM, scope, `internal/verifytree/verify_crash_integration_test.go:58-87`. G2's "a failed step ends its flow" is not built for the crash table. Its rows now share one scratch repo and verify directory, but the loop ignores `t.Run`'s result, so a failed row does not end the flow. The pause-hold table does end it (`verify_integration_test.go:819-825`, `if !t.Run(...) { return }`). The test's own doc (`:18-20`) presents the table as an ordered run over shared state.
   - Evidence: `verify_crash_integration_test.go:59`; board entry Scope, second bullet.
   - Fix: wrap the row call in `if !t.Run(tt.name, ...) { return }`.

2. LOW, scope, `internal/verifytree/verify_integration_test.go:60`, `:166`, `:603` and `verify_crash_integration_test.go:25`. Four top-level tests still each build their own scratch repo, about 6 git calls each. G1 asks for per-test builds to be folded, and G5 asks the description to say so when such a fold sheds little. The crash rows fail, write no record and leave the tree clean. They could therefore run as steps of `TestVerify_Scenario`, after its failing-command step. The summary says only that `TestVerify_PerCommandRecord` and `TestVerify_Scenario` "already built one repository each and are unchanged". It does not say that folding the remaining per-test repos would shed little.
   - Evidence: `newScratch` calls at the lines above; `_lym/landing/summary.md`, under Design decisions.
   - Fix: either fold, or state in the change description that the remaining per-test repos are kept because a further fold sheds little.

Tool calls:
- `lym gate report --help`: to learn which verb reports `package_costs`, which my context lacked.
- `lym gate report --slug test-fold-verifytree | jq` on `package_costs`: to check G6's before and after figures and their host.
- `hostname` plus the gate calls through `jq`: to check that the after call did not run on this machine.
- `git log -1` of the tip and HEAD: to check that the after measurement followed the branch tip's commit.

No throwaway repositories were created.
