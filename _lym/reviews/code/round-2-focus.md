---
round: 2
focus:
  - "internal/beamcli/dobbydeps.go tearDownLeftover: for a halted review's pair, check what happens to the pairteardown.Result that teardown.Run returns, including its Warning, and whether the run's batten run record is left standing after a successful removal. Settle whether the run then leaves the dobby's run list the way a landed review's does (see internal/pairteardown/followup.go BattenFollowUp, internal/runfsm/state.go ordering of batten record against BoardDone, and internal/dobbyengine/donerun.go clearDoneRuns)."
  - "internal/beamcli/dobbydeps.go tearDownLeftover: for LeftoverHaltedReview, check the pairteardown.Request fields QuietWait and RefuseWhenBusy against waitQuiet in internal/pairteardown/teardown.go, and settle whether a resume that starts between the tick's view and the teardown can have its live driver ended."
  - "pattern/PATTERN-pair-remote.md and internal/pairteardown (Request.Landed doc in teardown.go, removalOf doc in removal.go, Board claim paragraph of doc.go): check that the docs list every leftover kind the dobby tears down, including the halted review, and that Landed's described meaning matches every caller that sets it."
---
