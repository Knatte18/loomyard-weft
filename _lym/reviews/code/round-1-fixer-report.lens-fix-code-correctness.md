```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed for F1 and F2.

- **LOW** — the changed `bisectBatch` call `failedTestsProbe(finalizeName, failed, chainFailures)` in `internal/landingshed/finalize_batch.go`, and `leadBatch` passing `chainFailures` to it: no test covers this handoff, so F1's defect can come back with the new tests still passing.
  - **Concrete case:** pass `nil` at either site. `coversGate` is then true for the partial probe, and a passing prefix skips its whole gate again.
  - **Why the new rows miss it:** `FailureRerunInTwoTiers` stops at `gateChainCommit`'s return value. `GateFailedInAnotherTierToo` and `PartialProbePasses` build their inputs by hand. The parent's grep of the `finalize*_test.go` files showed no `leadBatch` or `BuildChain` flow test.
  - **Weight:** the break would land unchecked code. A bisection flow test would close the gap, as F1's `fix` offered as an alternative.

No wrong result or broken caller found. The chain's first gate call has no `--stop-on-fail`, so its report names every tier's failures. A report that can't be fully named gets no rerun and no probe.

One point outside my lens: `_lym/landing/summary.md` gives the tier stop as the only way a probe ends up partial. A test that passes on the chain gate's rerun also leaves it partial.

I made no further tool calls.
