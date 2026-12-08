```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that would fail if it broke.

**Per critical behaviour, the test that pins it:**
1. A young lone gate is stopped by a joining run, the leader takes it into its batch, gates the chain once, and both runs land. If `gateAndFix`'s joined check were dropped, the leader would land ungated. Pinned by `TestFinalizeQueue_LandsABatch` phase `ARunJoiningWhileALoneLeadersGateIsYoungLandsInItsBatch` (`internal/loomcli/finalize_queue_batch_test.go:144-193`).
2. A young chain gate (batch of two or more) is stopped by a joining run, and `leadBatch` returns false with no verdict. **None.** If the `fz.join.joined` check at `finalize_batch.go:469` broke, `gateChainCommit` would return a zero result with an empty reason (`finalize_batch.go:677-678`). `judgeBatchGate` reads that as `batchGatePassed` (`finalize_batch.go:175`), so `landPrefix` would land a chain whose gate was cancelled.
3. A run a gate was already stopped for never stops another gate of the same pass, which bounds the restart loop. Pinned by row `RunAlreadySeenJoinsNoMore` (`internal/landingshed/finalize_join_test.go`).
4. Nothing joins a full batch. Pinned by row `FullBatchTakesNone` (same file).
5. A joining run whose holder's mark can still take it skips its pre-verify and is gated once, under the lock. Pinned by the row `a run the holder's young gate can take is gated under the lock alone` in `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` (`internal/landingshed/finalize_preverify_test.go:79`), plus the `leaderTakesRun` table.
6. The gate mark never lists as a queue entry, and a dead leader's mark reads as none, so an older binary's listing still reads the queue. Pinned by `GateMarkStandsApartFromTheEntriesUntilRemovedOrItsLeaderDies` (`internal/landingqueue/queue_test.go:135-160`).
7. The merge-in-required retry still runs exactly once after `retried` moved into its branch. Pinned by the existing `TestFinalize_MergeInRequiredRetry` (`internal/landingshed/finalize_test.go:391`).
8. The `batch_restart_min` default of 3, and a value below 0 reading as 0. Pinned by `TestLoadConfig_TemplateDefaults` and `TestConfig_BatchWaitAndRestart` (`internal/landingshed/config_test.go`).

**Findings:**
- **MEDIUM, design** — `internal/landingshed/finalize_batch.go:469`. No test covers a young chain gate stopped by a joining run. If that branch broke, the cancelled gate's zero result would read as a pass and the chain would land ungated. Evidence: `finalize_batch.go:465-478` and `677-678`; the only flow test of a stopped gate stops the lone gate (`finalize_queue_batch_test.go:144-193`). Fix: add a phase or row where a leader of two runs has its chain gate stopped by a third run, and assert that the cancelled gate lands nothing and the rebuilt chain is gated.

The diff adds no redundant narrow test. The two table tests in `finalize_join_test.go` are cheap pure tests of separate rules, and their corners are rows, not separate tests.

Tool calls:
- grep for `ErrMergeInRequired` in landingshed and loomcli tests: my context did not show which test pins the retry-once behaviour the loop rework touches.

No throwaway repositories created.
