# Tell hubs about the operator-step user note when it is built

`autonomy-two-lev-followup-a5f6b1` · Task · enhancement, dobby, board · draft

Depends on: [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md)

The user note on a step only the operator can take (D3 of the autonomy-two-levels record) is now built: commit 32da8fcb7 (run-relay-split) has the run relay file one `user` note naming the commands on a halt of class `operator-step`.
The reconcile notice (operatorStepLine in internal/dobbyengine/autonomyfold.go) still names only the hold and the Slack post.
This work tells the prime orch in that notice that both autonomy levels now post that note.

The arbiter of run autonomy-two-levels left this work outside the run when it ruled finding F6 of round 1 at Code-Bouncer: Accept the gap. That part's reconcile notice names only the hold and the Slack post on an operator-only step, since D3's user note was outside its Delivers and no code wrote one.
