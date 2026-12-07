```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical or previously broken behaviours, and the test that pins each:**

1. **`treeBound` hands out units in the order tests ask** (`heavytree_test.go:75-87`). This fixes a defect that broke before: farm tests waited 30–39 s while one-unit asks took each freed unit (commit `dce61b059`). No test pins it. If ordering regresses into a hang, for example when `servedTicket` is never advanced, every tier1 run of the package hangs, so the gate's run catches it. If it regresses back into starvation, only timing shows it.
2. **A test inside a holder takes no units**, which prevents a deadlock (`heavytree_test.go:65-74`). The diff leaves this unchanged. Every tier1 run with the nested `startGate` and step holds covers it: `test_integration_test.go:400`, `scopes_integration_test.go:874`, now under the flow-wide holds at `test_integration_test.go:707`, `scopes_integration_test.go:102` and `detachfront_integration_test.go:314`. A break hangs the run.
3. **Farm flows split into `TestFarmLeaseFlowsOnOneLiveFarm` and `TestFarmWorktreeFlowsOnOneLiveFarm`** (`farmrun_integration_linux_test.go:664-716`). No flow or assertion changed. Every flow of the old `TestFarmFlowsOnOneLiveFarm` is still run by one of the two tests, so its behaviours stay pinned.
4. **New weights (`lightTreeUnits`, `gateTreeUnits`, `farmTreeUnits`, `heavyTreeUnits`) and the wait log** (`heavytree_test.go:19-27`, `81-83`). These change test scheduling only. They don't break code, lose data or corrupt a record, and they didn't break before, so no test is required.
5. **`TestGateRunner` now holds at the top of the test** (`test_integration_test.go:1756`). Its steps' runner and lease assertions are unchanged and still pinned by the test itself.

**Narrow tests:** the split adds two tests where there was one. The split exists so the flows run in parallel, which is what the board entry asks for, and no broad test could hold them without losing that. This is not a finding.

**Findings**

- **LOW · design** · `internal/gatecli/heavytree_test.go:75-87`
  - **Summary:** No test pins the ordered hand-out the diff adds to fix the observed starvation. A regression to unordered hand-out would only show up as slower runs.
  - **Evidence:** the grep below finds no reference to `newTreeBound` or `treeBound` outside `heavytree_test.go`. Commit `dce61b059` records the starvation: "farm tests waited 30 to 39 s for units in a tier1 run".
  - **Fix:** if kept, add one tier0 row over a `newTreeBound(2)` with subtests: a one-unit holder, then a two-unit ask, then a later one-unit ask. Assert the two-unit ask is served before the later one-unit ask.
  - **Note for the handler:** this is test scaffolding. Its break lands no wrong code, data or record, so you may judge it below the bar and reject it.

No throwaway repositories created.

Tool calls:
1. `grep` for `newTreeBound`, `treeBound` and `heavyTreeWaitShown` in `_test.go` files outside `heavytree_test.go`: my context did not show whether any test exercises the bound.
