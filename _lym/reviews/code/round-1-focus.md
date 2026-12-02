---
round: 1
focus:
  - "internal/shuttleengine/stop.go `updateRelaunchRecord`: the fold runs inside the `updateRunState` callback and `run.unrecordedUsageWaits = nil` runs after it. Settle whether any path clears the held waits when the write did not carry them, or keeps them after one did (the `errLeaveRunRecord` terminal path, the `!found` path, a failed read)."
  - "Other writers of the run's record that bypass `updateRelaunchRecord` (grep `updateRunState` and `saveRunState` in internal/shuttleengine, and the reader in wait.go near `unrecordedUsageWaits`). Settle whether one can still write the record without the held wait, and whether the answer key's idea (keep an ended wait in memory until a write that includes it succeeds) holds for it."
  - "internal/shuttleengine/usagelimitwait.go `beginUsageLimitWait` and `finishUsageLimitWait`: the removed `stopped` and `clearUnrecordedUsageWaits` logic. Settle whether behavior is preserved when a write returns `stopped`, and whether the ended-wait handling on the failure branch still holds the lock discipline (`recordMu`) that `updateRelaunchRecord` now takes."
  - "internal/shuttleengine/usagelimitwait_test.go `TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut`: against the answer key's test (two writes fail, the third carries the ended wait). Settle whether it fails on the code before the fix, whether its skip guard is sound, and whether it duplicates the existing test `TestRun_ObservePause_CountsAnEndedUsageLimitWaitTheRecordNeverTook`."
  - "Commit 0d216d977's `Root-Cause:` trailer: settle whether it names the defect the diff removes."
---

Seed focus for round 1. The answer key is the board entry under `## Goal`; the record's other sections are empty.
