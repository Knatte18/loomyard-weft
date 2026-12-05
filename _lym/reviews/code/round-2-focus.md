---
round: 2
focus:
  - "internal/shedengine tests: does any test read the status's HaltKind after a Halt Stuck (persisted in persistHalt, run.go) and after the clearing writes persistMarked (run.go), Goto and Relaunch (goto.go), and WriteFailedStop (failedstop.go)? Settle whether a break of the write or of any clear would fail a test."
  - "internal/reportengine/timingstops.go settlerOf: does a go-rule settle record with action shedrun.SettleLandingRerun credit the stop to the shed, as the restep and verify-retry records do, and does its doc comment name it?"
  - "internal/shedrun/intents.go FinishCancel: does a blocked run moved to cancelled leave a stale halt_kind, against the claim in Status.HaltKind's doc in internal/shedengine/status.go and in internal/shedengine/doc.go that every other write clears it?"
---

Focus lists the sites the round 1 fixes touched, so the fresh review checks that they hold and add no tests beyond the broad ones the repository keeps.
