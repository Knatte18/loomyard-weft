---
round: 1
focus:
  - "internal/creelcli/smoke_broker_test.go, TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker: does every tented start that is not meant to end at its cap now run under brokerLoadedCap, and is the caller's initial cap (in newBrokerHub / setConfig) set to brokerLoadedCap, so no caller call is still raced against the 3 s cap?"
  - "The reordering around the second tented run (joinCode/joinOut taken before hub.callerCap(brokerLoadedCap) and before hub.list): does the join still happen while the first run is unfinished, with the same observable outcome as before, and does the cap switch sit only between calls as callerCap's comment requires?"
  - "The step 10 start wrapped in callerCap(brokerKeepWarmCap) / callerCap(brokerLoadedCap): are all starts that assert an exit at the cap covered by the 3 s window, and does any early t.Fatalf or return between the two callerCap calls leave the cap wrong for later steps?"
  - "Tests still check what they say: with the cap raised, do the cap-asserting steps still prove a call ends at its cap, and do the brokerCallWindow and brokerLoadedCap relations still hold for the longer waits?"
  - "Commit message and scope against the decision record: the one decision is no red-first test and a loaded cap with a drop to 3 s only around cap-asserting starts; does the diff stay inside that and does the commit message state it?"
---

Single-file test change; the decision record carries no rulings beyond the no-test-seam decision, so the focus is on cap coverage, call ordering and cap restoration.
