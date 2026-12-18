---
round: 2
focus:
  - "In internal/relayengine/settled.go `settledStop`, check which item kinds the EscalationDecided drop applies to. A run post or run notice stamped as a review or budget escalation, such as the driver's hand-back notice after an arbiter recorded a circling decision and handed on, must still be judged by state and halt key and reach the parent. Only a run-watch halt line for a decided round may be dropped."
  - "Check that the prose describing the drop (the `settledStop` doc comment, internal/relayengine/doc.go, docs/overview.md, the `RunStatus.EscalationDecided` field doc in internal/relayengine/relayer.go and the `DecidedEscalation` doc in internal/shedadapters/circling.go) matches the code's scope and does not claim a resume is due or under way."
  - "In internal/beamcli/dobbyrelay.go `pairRunState`, check that a test drives the real wiring (the awaiting gate, the Bouncer row's run_subdir lookup and the join under loomengine.LoomReviewsDir(pair)). It should show EscalationDecided true with a decision file present and false without."
  - "In `pairRunState`, check what happens when the Bouncer-row lookup or the decision read returns an error. The relay should still judge the run by its state and halt key, with EscalationDecided false, and the doc comment and _lym/landing/summary.md should say the same."
---
