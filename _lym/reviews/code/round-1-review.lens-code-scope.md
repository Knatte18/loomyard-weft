```yaml
lens: code-scope
outcome: reported
```

Scope lens (code-scope): each goal point traced to the diff's changes, and each change traced back to a goal point.

**Decisions** (the `## Goal` points; the record has no `Added after Discussion` entries):
- G1: mark the four farm-rig tests for the landing key only, and leave the five light farm tests in the task gate.
- G2: shorten the injected waits the non-farm flows wait out, "the 4 s join cap and the 3 s and 1 s timeouts", in `TestGateTest_DetachedRun_FrontLifeCycle`, `TestGateTest_LiveFlowsOverOneHub` and the flows like them. Every row that must time out keeps a unit it reaches at once.
- G3: `TestRunBuild`'s rows that must not time out get a one-minute bound, and only the row that must time out keeps the short unit.
- G4: measure two tier1 calls before and two after with `--gate` naming the task key, the package alone, the gate status read before each call, and the figures in the change description.

**Per change:**
- C1: `//lym:only parent-align finalize` on `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns`, `TestFarmListenerLifeCycle`, `TestFarmLeaseFlowsOnOneLiveFarm` and `TestFarmWorktreeFlowsOnOneLiveFarm` traces to G1. These are the four rig tests in the report's table (report.md:149-152 and 175-178), and no light farm test is marked.
- C2: the new bullet in `pattern/PATTERN-test-speed.md` is forced by C1. The rule document lists which tests carry the landing keys.
- C3: the join cap is now computed from the first call's lease plus `joinMargin`, replacing the fixed `joinCap = "4s"` (`detachfront_integration_test.go:84` and `:511-517`). Traces to G2.
- C4: the timeout row's unit goes from 3s to 1s (`test_integration_test.go:1095`). Traces to G2.
- C5: `TestRunBuild` gets `timeoutUnit` 200ms for the timeout row and a 1-minute `unit` for the other rows (`tierrun_test.go:263-297`). Traces to G3.
- C6: the report's preamble becomes `status: acted-on` with a new outcome, and the index entry in `docs/research/README.md` changes with it. Forced by C1, C3 and C4: `PATTERN-research-preamble` says a change acting on a study updates both in the same change.

**Per decision:**
- G1: C1, plus C2 forced by it.
- G2: C3 and C4. The "1 s timeouts" part has no change (finding 1).
- G3: C5.
- G4: not in the diff by design; the figures are in `_lym/landing/summary.md` "## Measurements", a table of two calls a side using `--gate darn-write ./internal/gatecli`, with the gate status read before each call. The diff needs no change for it.

**Findings:**

1. LOW, class `scope`, at `internal/gatecli/scopes_integration_test.go:908`: G2 also names "the 1 s timeouts", but the diff shortens none of them.
   - The one non-farm 1 s timeout row, in `TestGateTest_FailureAndObserverFlows` (scopes_integration_test.go:908, `helperUnitEnv + "=1s"`), keeps its unit.
   - The other 1 s timeout the report counts, `TestFarmLeaseFlowsOnOneLiveFarm`'s (report.md:177), is in a rig test that C1 already moves to landing, so it is no longer a non-farm wait.
   - The change description's "## Design decisions" gives a reason for keeping 1 s: below it, the timeout can kill the stand-in before it records itself. That fits the goal's own guard that a row which must time out keeps a unit it reaches at once.
   - The goal's text still asks for the 1 s timeouts to be shortened, and neither a ruling nor a commit message records the narrowing.
   - Fix: none needed in the code. Name the kept 1 s row and its reason in a commit message or keep it in the change description, so the parent can accept the narrowing.
   - Evidence: decision-record.md "The change" bullet 2; scopes_integration_test.go:908; summary.md "Design decisions" bullet 2.

2. No other scope finding. `joinGrace = "3s"` (detachfront_integration_test.go:77) is not one of the waits G2 names (the join cap, the 3 s tier timeout and the 1 s timeout). The 500 ms build timeout row (test_integration_test.go:1054) is already below the waits G2 names. No change traces to nothing.

Tool calls: none; the inherited context already held everything this lens needed. I created no throwaway repositories.
