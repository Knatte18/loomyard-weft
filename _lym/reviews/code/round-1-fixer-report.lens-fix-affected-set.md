```yaml
lens: fix-affected-set
outcome: reported
```

Task: check the fix covers every member of the sets under F1, F2 and F3.

No findings.

- **F2:** every non-test reader of go-rule settle actions was searched. `timingstops.go:309` was the only condition that credits the shed on a go-rule record and lacked `SettleLandingRerun`. The other `SettleRestep` readers (`sheddriver/stopcount.go:45`, `settle.go:101`, `driverules.go:263,275`, `loomengine/arbiter.go:71`) read restep for their own counting and are not a settler attribution. The review recorded that `CountAtRow` leaves the re-run out of `lymSettles` on purpose.
- **F3:** `internal/shedrun/intents.go:60` is the only non-test site that sets `State = StateCancelled`, and the fix clears `HaltKind` there. All `HaltKind` writes in non-test code are the persist write at `run.go:977`, the clears in `goto.go:159` and `goto.go:302`, the clear in `failedstop.go:91` and the new clear in `intents.go:61`. The `landingshed` assignments set a different type or the producer's output, not the status field.
- **F1:** the test covers the persist write and the clears in `Goto`, `Relaunch` and `WriteFailedStop`. The clear in `persistMarked` is the same assignment as the persist write at `run.go:977`.
- **Unchecked:** whether the `intents.go` change has a test of its own. F3's fix did not require one, and `HaltKind` is not asserted in a `FinishCancel` test.

Calls made:
1. One `grep` over `internal`, in three parts for `SettleVerifyRetry`/`SettleRestep`, `StateCancelled` and `HaltKind =`: my context lacked a search for the other sites in each set.

No throwaway repositories were created.
