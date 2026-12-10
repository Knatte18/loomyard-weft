```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1, F3, F4; F2 follows F1).

**1. LOW: the new test checks the order list, but not which write each step makes**
- Changed text: `queueUpkeepOrder`, `runQueueUpkeep` and `TestQueueUpkeepOrder_BackstopsBeforeItPrunes` in `internal/landingshed/finalize_queue.go` and `finalize_queue_test.go`.
- Case: swap the bodies of `runQueueUpkeep`'s two switch cases, so that `upkeepBackstop` calls `Queue.Prune()` and `upkeepPrune` calls `Queue.Backstop(...)`. At run time that puts Prune before Backstop, and `TestQueueUpkeepOrder_BackstopsBeforeItPrunes` still passes, because it only compares the list `queueUpkeepOrder()` returns.
- Why it matters: the review's premise was "swapping the two calls now fails no test". The proposal closes that only for a swap inside `queueUpkeepOrder`. The step-to-call mapping lives in a separate switch that no test covers.
- Evidence: the switch in `runQueueUpkeep`, and the test, which asserts only `slices.Equal(queueUpkeepOrder(), want)`.

**2. LOW: the `queueUpkeepOrder` doc's prune clause can be read as wrong**
- Changed text: "and the prune keeps only the entries of dead runs that hold an outcome."
- The comment is meant to say that among dead runs, only those holding an outcome keep their entries. It also reads as "the prune keeps only dead runs' entries that hold an outcome", which implies a live run's entry is dropped.
- Prune actually keeps every live run's entry: `internal/landingqueue/queue.go:270` reads "Prune removes every entry that has no outcome and whose owner is dead". The proposal's own wording, "the prune keeps only entries that hold an outcome", was plainly false for live entries. The fixer narrowed it but left it ambiguous.
- A wording such as "the prune drops a dead run's entry only when it holds no outcome" would follow queue.go:270.

**F3 holds:** `runsHubStartStates` is read only through `runsHubRegistrations` → `runsHubRegistration`. Its sole caller is `newRunsFixture` (`runshub_helper_test.go:72`), so the new doc line is accurate.

**F4 holds:** `pushParent` makes no ledger or `RecordLanding` write when `!handOff.ledger`. `recordLanding` is called by its callers, such as `landHeld`, before `pushParent`, so "records no landing" is accurate for `pushParent` itself.

No throwaway repositories created.

Tool calls:
- grep of the fixture and registration symbols in `internal/loomcli`: my context held only lines 15–34 of `runshub_helper_test.go`.
- `runshub_helper_test.go:50-80`: to read `newRunsFixture` and `newRegisteredRunsFixture`, which my context lacked.
- grep for `runsHubRegistration(` callers: to confirm `newRunsFixture` is its only caller.
- `recordLanding` and `pushParent`'s hand-off branch in `finalize.go`: to test F4's "records no landing" claim, which my context did not cover.
