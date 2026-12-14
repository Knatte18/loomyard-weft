---
round: 2
focus:
  - "In internal/loomcli/aheadwiring.go, does any test fail if aheadOfSetter stops routing SetAheadOf through writeThroughDeferredPush? Check the tests of the helper and of the real setter, including internal/loomcli/readsfamily_ahead_test.go."
  - "In internal/boardengine/board.go writePushed, a SetAheadOf that changes nothing is expected to still pull and push a commit that a deferred push left standing. Does a test pin that behaviour, which the retry and the board-push transient class both depend on?"
  - "Do the TransientBoardPush comment in internal/shedengine/transient.go and the writeThroughDeferredPush comment in internal/loomcli/aheadwiring.go match the code? Compare them with what a re-step does for both SetAheadOf sites (internal/loomshed/dependencyawait.go and the set in writeVerdict in internal/loomshed/aheadcheck.go) and with every holder of the board write lock that can defer a push (retryBoltPush in internal/fabricengine/pushclassified.go)."
  - "What happens when the run is cancelled while writeThroughDeferredPush in internal/loomcli/aheadwiring.go is waiting: how long does the row go on, what failure is recorded, and do the code and its comment agree on it?"
  - "Does _lym/landing/summary.md describe every board write whose failure class changed now that every ErrPushDeferred is classed board-push, including Finalize's done mark (MarkTaskDone in internal/loomcli/landingdeps.go, markTaskDone in internal/landingshed/finalize.go)?"
---
