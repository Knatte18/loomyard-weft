# Tell hubs about the operator-step user note when it is built

`autonomy-two-lev-followup-a5f6b1` · Note · enhancement, dobby, board

When the user note on a step only the operator can take (D3 of the autonomy-two-levels record) is built, the part that builds it should tell the prime orch in a notice that both autonomy levels now post that note. The autonomy-two-levels reconcile notice (operatorStepLine in internal/dobbyengine/autonomyfold.go) names only the hold and the Slack post, because no code wrote a user note when it landed.

The arbiter of run autonomy-two-levels left this work outside the run when it ruled finding F6 of round 1 at Code-Bouncer: Accept the gap. This part's reconcile notice names only the hold and the Slack post on an operator-only step, which this build makes. It names no user note, since D3's user note is outside this part's Delivers and no code writes one.
