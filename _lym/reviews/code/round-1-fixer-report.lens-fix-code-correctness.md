```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** check the correctness of the code the fix changed (fix-code-correctness lens).

1. **MEDIUM.** `internal/landingshed/finalize_hold.go`, `waitForHold` (the `undecided` / `ClearFailed` change and its new docstring sentence "One that had no outcome when the wait began has none again once nothing holds the landing").
   **Summary:** the outcome is restored only when the same call sees the hold end, so F5's defect remains after a halt and resume, and the sentence claims more than the code does.
   **Evidence:** take an entry with no outcome and a standing hold. `keepOutOfBatches` sets `failed`. A pause then returns through `lockEnding(... parentlock.ErrPaused)`; a cancel, a sleep error or a killed process also leaves without `ClearFailed`. The hold then ends and the run is resumed. `hold.stands()` is false, so the function returns nil at its top, and even if a hold still stood, `undecided` would now be false because `entry.Outcome == failed`. `Store.Join` keeps a failed outcome, so the run lands alone, which is what F5 describes. The `nothingLeftToLand` exit also leaves `failed`, which does no harm because that run lands as held.

2. **LOW.** `internal/landingqueue/queue.go`, `ClearFailed`, as called from `waitForHold`.
   **Summary:** it clears any failed outcome, including one a batch leader wrote during the wait, not only the one the wait itself wrote.
   **Evidence:** the entry is still queued with no outcome from an earlier pass, and a leader has already taken it past its member check. A hold is then written, and this run's `keepOutOfBatches` sets `failed` at its task head. The leader's `bisectBatch` next calls `SetOutcome(culprit, OutcomeFailed, chainCommit)`. When the hold ends, `ClearFailed` erases that gate verdict, and a later batch takes the failing work again and has to bisect it again. The window is narrow.

No other findings. I traced these:
- **F1:** the `len(tasks) == 0` guard, and its new assertion, which failed when the guard was disabled.
- **F6:** the unread-hold log, and `facts.held`.
- **F7:** the message change.
- **F2:** both breaks made the test fail.

Tool calls: none.
