```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

- **F5:** `TestQueueUpkeepOrder_BackstopsBeforeItPrunes` compares `queueUpkeepOrder()` with the literal `[upkeepBackstop, upkeepPrune]`. When the fixer reversed the slice, the gate showed the test fail with `queueUpkeepOrder() = [1 0]; want [0 1]`, so it catches the defect. Its only callee is `queueUpkeepOrder`, which has no failure path. Nothing in Go or markdown still refers to the removed `TestRunQueueUpkeep_BackstopsADeadMoversRunBeforeItPrunes` outside the review records. `landingqueue` stays imported, still used by `TestDecideQueueAction_PicksWhatTheRunDoesWithItsEntry`, and `slices` is still used. The package passed tier0.
- **F6:** the ratchet entry now reads 1705, which matches `wc -l internal/landingshed/finalize.go`. `TestFileLength` passed in the fixer's tier0 run of `./cmd/lym`.

Tool calls:
- One grep for leftover references to the removed test name, plus a fresh line count of `finalize.go`. My context showed neither the whole repository nor the count after the commits.

Throwaway repositories created: none.
