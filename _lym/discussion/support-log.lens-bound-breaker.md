```yaml
lens: bound-breaker
outcome: reported
```

Task: attack the record's bounds, guards and claims about existing code (bound-breaker lens).

**Findings**

1. **MEDIUM. D4's statement of accepted loss: it claims rules that `internal/landingshed` does not hold.**
   - D4 says `internal/landingshed` "holds each of their rules at tier0, as pure functions or over its standing fakes".
   - That covers the batch given up for its leader, the ledger skip, the leader that died before its landings, and the failure-flow cases.
   - The coverage mapping from exploration names no tier0 row for any of these:
     - **Leader died, prune before landings:** no row; only a partial match in `TestDecideQueueAction_…`.
     - **Ledger skip with pushes skipped:** no row; `TestMarkRecords_…` holds the records rule, not the ledger skip.
     - **Queue directory that is a file, and failed entry removal keeps done:** no row.
     - **Give-up after repeated rebuilds:** only `TestStepAfterBisection_…`, which decides the step, not the rebuild count.
   - As written, the reviewer's D2/D4 criterion ("the tier0 row that holds its rule") cannot be met for these phases, and D3 is never triggered for them.
   - Fix: list these rules as D3 extractions, or keep them as flow steps.

2. **MEDIUM. D1: the 6 s bound is not measurable as stated.**
   - D1 says no top-level tier1 test may run longer than "6 s alone in the same calls, read from its `--- PASS` line".
   - The same calls are whole-package runs: 12 tests in parallel under `GOMAXPROCS=4`, or more at a tier that holds more tests. A test's PASS time there is not its time alone.
   - Counterexample: `TestFinalizeQueue_LandsABatch` ran 11.8 s alone in the study's B07 call and 53.9 s in the baseline package call.
   - The bound needs a `-run` call per test, or it must be restated as the time within the package call.

3. **LOW. Constraints, the baseline line: "no other test above 12 s" is false.**
   - In the same log, `TestFinalize_IndexRowOverRealParents` took 19.41 s and `TestFinalizeQueue_FailureFlow` took 16.64 s.
   - Neither is among "the twelve slowest queue tests 30.5 to 53.9 s".

4. **LOW. D10 versus the report's preamble today.**
   - D10 says the status "becomes `acted-on` only when every rank is acted on or declined".
   - The preamble in context already reads `status: acted-on`, with ranks 3, 4, 6 and 7 open. (The `ba53a2d4d` message said "status stays open".)
   - So the record's rule contradicts the state it edits. Say whether the change sets the status back to `open` or leaves it.

5. **LOW. D4: "adding no run through fabric while it runs" against the steps each flow needs.**
   - The batch flow lands three runs, needs a conflicting member, and rebuilds over a moved parent.
   - The bisect flow needs three or more runs plus a culprit that gets a second gate after its fix.
   - The four-pair template cannot serve both. Nothing states that each flow gets a template with enough pairs, which D7's "as few registrations as distinct start states" pushes against.
   - Not a contradiction, but the bound holds only if the plan registers templates per flow.

6. **LOW. D8's bound is incomplete.**
   - It names "a loop over one site passes as one".
   - A package helper such as `newRunsFixture`, which calls `hubforge.CopyRegistered` once for many callers, is also one site, so the cap does not count copies through helpers.
   - That gap is larger than the loop case and goes unnamed.

7. **LOW. D1: the "no other gate run held" start condition is a race.**
   - Another worktree's run can take a slot after the status read; the baseline's beside-run was exactly this case.
   - Bound it by reading the gate run records over each call's span, as the study did.

**Claims attacked**

- **D1, tier2 ≤ 25 s:** held. The hub's tier2 key sets `LYM_TEST_TIER: 0-2`, so the tier2 call runs the whole package. The target is the package at 0-2, consistent with the study's 46.5 s.
- **D1, longest-test bound:** broken (finding 2).
- **D1, quiet-start condition:** weak (finding 7).
- **D2, critical-guard step rule:** held.
- **D3, no new stand-ins, and the extraction changes no behaviour:** held as a bound. Kept flows run the code that calls each extracted function.
- **D4, flows add no run:** held only if templates are sized per flow (finding 5).
- **D4, statement of accepted loss:** broken (finding 1).
- **D5, owed-tip decision moves to `runpusher` at tier0:** held. `TestDecideParentPush` is a pure table, so the move fits its shape.
- **D6, serial test passes its env var to the process it starts:** held.
  - `hubevents_integration_test.go` only does `t.Setenv(agentname.StrandNameEnv, "")`, then spawns `lym` through `runLymVerb`.
  - Setting that variable in the child's env instead is feasible.
- **D7, per-binary stencil cache:** held.
- **D8, cap bound:** incomplete (finding 6).
- **D9:** not attacked; no claim checkable from context.
- **D10, preamble status rule:** broken (finding 4).
- **Constraints, `internal/landingshed` runs no queued Finalize over real git:** held, per the exploration mapping.
- **Constraints, the baseline figure:** broken (finding 3).

**Tool calls**

- One grep of `hubevents_integration_test.go` for `Setenv` and spawns, plus the hub's `gate.yaml` tier2 `LYM_TEST_TIER`. My context lacked how the serial test uses env and which tiers a tier2 call runs.
