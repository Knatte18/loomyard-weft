```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: check that F1's fix covers every member of its set, the sites that reach the probe branch.

- The only callers of `gateChainCommit` are `leadBatch` (finalize_batch.go:284, zero probe) and `bisectBatch` (finalize_batch.go:328, real probe). The new test calls `gateChainCommit` directly, so it covers both.
- `newBatchGate` has one caller, `gateChainCommit` (finalize_batch.go:460), which is where `batchVerify` is applied. No other site builds a batch gate that needs the seam.
- `failedTestsProbe` is called only by `bisectBatch` (finalize_batch.go:326).
- `batchVerify` is set only in the new test and read only in `gateChainCommit`, so a production `Finalize` leaves it nil.

Unchecked: nothing. The review has one finding.

Tool calls:
1. `grep` for `gateChainCommit`, `newBatchGate`, `batchVerify` and `failedTestsProbe(` across `internal`, to list every caller and seam site; my context had no repository-wide search.
