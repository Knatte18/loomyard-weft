```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out as proposed (F3, F5, F2, and F1's matcher).

No findings.

- **F1 (`MatchesRole`):** The matcher accepts `orch` and `orch-N` for N ≥ 2, the same form the other orch checks use. I found no launch kind it wrongly admits. The reviewer's row (used 99, expecting held) would have been held with the bug too, since a missing rate falls back to a key of 85. The fixer used 86 and not held, which does tell the two apart, and the red-check failed it.
- **F3 (wall-time start):** `orchsFirstRan` is set only on a counted pair, and a counted pair has `later.At > earlier.At`. So the denominator `now - orchsFirstRan` is positive whenever `active >= minimumActive`, and nothing divides by zero. A pair whose earlier sample holds no active launch is skipped, so the start can fall one sample after the real orch start. That overstates the rate slightly, and the review's fix accepts it. It is not a wrong result.
- **F5 (`'g'`, 2):** Rates under 100 print plainly, and a rate such as 0.004 prints as 0.004. A rate of 100 or more would print as `1e+02`. That needs a wall time under 0.01 h, which `minimum_active_time` rules out in practice, so I rate it too unlikely to report.
- **F2:** `**Door:** one-way` passed `lym loom validate-description`.

Tool calls: none. The context already held everything the lens needed. No throwaway repositories created.
