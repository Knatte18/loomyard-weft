```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (F1, F2, F3, F5, F6, F7, F8).

**LOW — F5: the new `ClearFailed` path in `waitForHold`, and its docstring line "One that had no outcome when the wait began has none again once nothing holds the landing."**
The proposal restores the entry only at the in-loop "a new read finds no hold" return, so the defect it describes remains on the other exits.
- Case: a run whose entry has an empty outcome reaches the wait, and `keepOutOfBatches` marks it failed.
- `lym loom pause --after Finalize` then ends the wait through the `parentlock.ErrPaused` return. A cancelled context or a killed process ends it too.
- The operator finishes the action and runs `lym loom resume`.
- `waitForHold` returns nil at `!hold.stands()`. Had the hold still stood, `undecided` would read false, because the outcome is already failed.
- `Store.Join` keeps the failed outcome, so the run lands alone and never in a batch.

The landing is still correct, only unbatched. The docstring sentence is also untrue for a wait that a pause ended.

**LOW — F5: `ClearFailed` in `internal/landingqueue/queue.go` and its call.**
The proposal protects only a landed outcome written during the wait, but a leader can also write a failed one.
- `bisectBatch` calls `SetOutcome(culprit, OutcomeFailed, chainCommit)` without reading that member's hold again.
- A leader that took this run before its hold was written can therefore record a real gate verdict while the run waits.
- `ClearFailed` then erases that verdict, although it was not the wait's own write.
- The run may join or lead a batch again with the commit that already failed, which costs another gate and bisection. No wrong code lands, because every chain is gated.

This needs a narrow race, with a live queued entry, a hold written after the leader's member check, and a culprit verdict during the wait.

I built no breaking case for F1, F2, F3, F6, F7 or F8. For F7, `refusedDependency` covers exactly `DependsOn` and `Holds`, so the new message is right.

Tool calls:
- `grep` of `refusedDependency` in `internal/boardengine/replay.go`: my context showed its call site and message, not the body, which F7's wording depends on.
