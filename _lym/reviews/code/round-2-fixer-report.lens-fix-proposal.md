```yaml
lens: fix-proposal
outcome: reported
```

Findings (fix-proposal lens, F1: `keysPerCase` 200 → 60):

**LOW** — `typinglag_linux_test.go:148-152`, the per-case summary line reports p99 and max.
- With 60 samples, `percentile(0.99)` is effectively the maximum. The summary line then prints p99 and max as two figures for the same sample.
- The change is still right. 60 keys is what the parent ruled, and the 38.7 s tier 2 run shows the budget is met.
- Evidence: the percentile helper at line 142 and its use at line 152. I did not read the index arithmetic inside `percentile`, so that equivalence is unverified.

I found nothing else wrong with the proposal:
- `sampleKey` (`keysPerCase / 2`, line 76) becomes 30. That is still inside the 0..59 loop at line 452, so the sampled key is still logged.
- The fail bound `keysPerCase/10` (line 479) becomes 6 of 60. The fraction is the same, and nothing becomes more fragile.
- The summary's added line says 60 keys and that new runs are not comparable with `report.md`.

Tool calls made (1):
- grep for `sampleKey`, `p99`, `percentile` and `latencies[` in the test file. I needed the uses of the derived constants and of the percentile calculation, which my context only showed up to line 70.
