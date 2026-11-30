```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, finding the test row that pins each behaviour the diff adds or changes.

**Per behaviour, the test that pins it:**
1. `gateAndFix` narrows (`&lt;call&gt; --diff`) after an up-to-date merge onto a tree another call passed: pinned by `TestFinalize_GateAndFixer` row "an unmoved parent and another call's pass of the tree".
2. `passedByAnotherCall` ignores the key's own whole and `--diff` passes: pinned by row "an unmoved parent and only the key's own passes". It holds both commands, so dropping either exclusion fails the row.
3. A merge that brought parent commits gates whole: pinned by row "a merge that brought parent commits".
4. A failed `treePasses` read gates whole: pinned by row "a record that cannot be read".
5. `passedByAnotherCall` gates whole when reading the gate command fails: none. It is a small branch.
6. `newVerifyGate`'s real `treePasses` wiring (`HeadTree(deps.WorktreeRoot)` plus `PassesOnTree(paths, tree)`): none. Every new row replaces the seam.
7. `gateCall` appends `gateslot.DiffCall` under `overDiff`, and `DiffCall` renders ` --diff`: pinned by row 1's exact command `"go test ./... --diff"`.
8. The narrowed gate is a local copy, so the fixer's re-run and the flaky rerun stay whole: none. Every row lands on the first gate. No row fails the narrowed gate and checks the command the fixer, or the rerun, then runs.
9. `--diff` without `--gate` is refused: pinned by `TestGateTest_RefusesBeforeResolvingTheHub` row "--diff without --gate names a key of scope all".
10. `--diff` beside a key of scope diff is refused: pinned by `TestGateTest_Scopes` "--diff runs a key of scope all…", its `wantRefusal` assertion.
11. `withGateScope` makes a scope-all key computed under `--diff`, from the merge base and not a green ancestor, with the guard step: pinned by the same subtest (`wantArgs`, `wantDerivation(f.mergeBase)`, `ScopeForm == "computed"`).
12. `--diff` through the detached runner, a capped agent call: none. `testRequest.words()` (`internal/gatecli/detachfront.go:344-386`) emits no `--diff`, so the runner rebuilds the call without it and runs the key whole. It also shares the whole call's detach key. A row would fail today.
13. `verifytree.PassesOnTree` filters by tree, and an old-format record holds none: pinned by `TestVerify_PerCommandRecord` assertions on HEAD's tree (literal `[roundB]`) and on the old-format record.
14. The docs, flag help and research scripts are static prose or no behaviour, so they are exempt.

**Findings:**

- **MEDIUM · design** · `internal/gatecli/detachfront.go:344` — `--diff` is lost on the detached-runner path, and no test covers that path. `words()` emits no `--diff`, so a capped agent call `lym gate test --gate finalize --diff` runs whole and joins the whole call's run. Evidence: `detachfront.go:344-386` and `:274`; `scopes_integration_test.go:464-475` covers only the in-process path.
- **LOW · design** · `internal/landingshed/verifygate.go:175` — no test drives the real `treePasses` wiring. A wrong worktree or record path in `newVerifyGate` would never narrow, and every test would still pass. Evidence: `verifygate.go:175-181`; `finalize_gate_test.go:708` replaces the seam in every row.
- **LOW · design** · `internal/landingshed/finalize.go:1307` — no row covers a failed narrowed gate. Nothing pins that the fixer's re-run (`newFixerRun(..., fz.gate)` at `finalize.go:1397`) and the flaky rerun gate whole, or whatever the design intends there. Evidence: `finalize.go:1307-1312, 1397`; `finalize_gate_test.go:81-84`, where every row calls `requireLanded`.
- **NIT · design** · `internal/landingshed/verifygate.go:192` — no row covers a gate-command read error in `passedByAnotherCall`. Evidence: `verifygate.go:192-196`.

Tool calls:
- grep of the landingshed test files for the fixture, `countingResolver.onMerge` and the `treePasses` seam: my context lacked the fixture's seam definitions behind the new table rows.
