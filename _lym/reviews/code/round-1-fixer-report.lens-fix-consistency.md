```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix change set (F1–F4) agrees with its surroundings.

1. **LOW**: `_lym/landing/summary.md`, `## Tests`, the `TestFlow_PlaceLogsWhyItGaveUpOnTheParent` bullet. The bullet was not updated for the new `ACancelLogsNoGiveUp` subtest.
   - Evidence: it still says the test "checks the waiting line, the give-up line and each reason in the captured log."
   - The test in `internal/kwinplace/flow_test.go` now also pins that a cancel during the parent wait logs no give-up line.

The other siblings I checked in context still agree:
- the `awaitParent` doc comment and the `parentAbsentWait` field comment
- the `doc.go` parent-wait paragraph
- the comment above the wait loop in `placeWindow`
- `summary.md`'s "What changes" section
- the `PATTERN-daemon-wakeups.md` poll entry
- the updated `NoParentEntry` want string against the new reason

The remaining `parentDeadline.IsZero()` check in `placeLocked` is not a missed twin of the removed clause. It covers the case where the window first needs an anchor under the lock.

Tool calls made: none.
