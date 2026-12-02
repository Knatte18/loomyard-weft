---
round: 2
focus:
  - "internal/shuttleengine/usagelimitwait_test.go, TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut: does a failing updateRelaunchRecord run while run.unrecordedUsageWaits is non-empty, so that emptying the list on a failed write (the clear in internal/shuttleengine/stop.go updateRelaunchRecord) would fail a test?"
  - "internal/shuttleengine/stop.go, updateRelaunchRecord's terminal branch and Stop: after a stop reloads run.state from disk, does the handle's copy still hold the held ended wait that finalize's whole-state save writes, and is unrecordedUsageWaits cleared only once the wait is in a record?"
  - "internal/shuttleengine/run.go, the unrecordedUsageWaits field doc: does it name only the writes that empty the list, given that markStarted, notifyHeld, setAPIContinued, finalize, typePendingPrompt and Stop write the record without emptying it?"
  - "_lym/landing/summary.md, Design decisions: does the whole-state-saves claim hold for a run a stop ended or a terminal updateRelaunchRecord, as the code stands?"
---
