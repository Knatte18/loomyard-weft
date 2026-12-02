---
round: 2
focus:
  - "In internal/loomcli/smoke_test.go, TestSmokeBootstrapLifecycle's died-driver subtest: settle whether a refused read gate on a poisoned run status file is checked to leave that file unwritten, given that internal/shedengine/run.go stepLocked's read gate (lines 211-219) has no test of its own and the commit removing TestSmokeRunStandalone carries no Loosened-Check trailer."
  - "In _lym/landing/summary.md and the message of commit c512a4160, settle whether the claims about TestRunFarmAttempt's dropped rows match what the remaining internal/gatecli farm tests cover, including drain refusals after the lease and the passing row's TransferSec and WallSec."
---
