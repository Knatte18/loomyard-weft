```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: check that every way forward the fix introduced can be reached and makes progress.

**MEDIUM.** Changed text: decision-record.md, the D4 acceptance criterion ("in the existing broad tests of `verifytree.Verify`, the landing verify, Webster's verify gate and the queue-batch Finalize, tier0: … each other site halts on a budget-only result with no rerun, bisection or fixer").
- Summary: no existing test drives the queue-batch Finalize's chain gate or bisection, so the criterion's "existing broad test" for that site cannot be extended. The implementer has to write a new test, and the criterion does not say so.
- Evidence: in `internal/landingshed/*_test.go`, nothing calls `gateChainCommit` or `bisectBatch` or reaches `leftOut`. The only `OutcomeFailed` use is a fixture write in `TestGatherBatch` (`internal/landingshed/finalize_gather_test.go:208`). The batch-related tests are `TestGatherBatch`, `TestGatherBatch_Cancelled` and `TestFinalize_WaitsForItsBatchOnAFirstPassOnly` (`finalize_gate_test.go:234`), and none of them reaches the bisection.

**LOW.** Changed text: D3, "It takes the route of the tier run it follows and holds that run's slots: the tier run's own local slots, or its farm attempt."
- Summary: today a farm attempt releases its lease when `runFarm` returns (`defer release()`, `internal/gatecli/farmroute.go:107-118`). The record does not say that the lease must stay held through the budget re-run, which "holds … its farm attempt" needs.
- Evidence: `farmroute.go:107` reads "runFarm runs run on the farm under lease, which it releases", and the `sync.OnceFunc` release is deferred.

Not a finding: D5 and D6's "un-narrowed Finalize records" can be told apart. `RunRecord` carries `GateKey` and `ScopeForm` (`internal/gateslot/runlog.go:65` onward), so the orch can pick such records.

Throwaway repositories created: none.

Tool calls:
1. Grepped RunRecord fields and verify test files, because the context lacked the record schema and the test inventory.
2. Read the `RunRecord` struct, the files that test the batch code and the Weaver tests, because the first glob missed `runlog.go`.
3. Listed the batch files and batch tests in landingshed, to find a queue-batch Finalize test.
4. Listed the Finalize test functions and the code that sets `ScopeForm`, to check whether narrowing is recorded and which tests exist.
5. Grepped tests of the bisection, because the context lacked the test coverage of `bisectBatch`.
6. Checked the one `OutcomeFailed` hit in the gather test, to confirm it is not a bisection test.
7. Read `farmroute.go:100-135` for the lease lifetime, which the context lacked. This was one call past the limit of 6.
