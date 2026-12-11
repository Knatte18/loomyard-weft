# Decide whether accepting over a BLOCKING finding stays held at full

`autonomy-levels-followup-952e81` · Note · enhancement, orch

The autonomy table keeps "accept a review round over an open BLOCKING finding, a red gate or an input that could not be read" held at full,
so such a round holds the run for the operator as a knock-off, while the operator decision of 2026-12-11 says the orch decides every cell at full.
The autonomy-levels-matrix run kept the cell held, because changing it would change what the accept verb enforces, outside that task.
Whether the orch should take this cell at full, with a report, is a question for the operator.

The arbiter of run autonomy-levels-matrix left this work outside the run when it ruled finding F12 of round 1 at Code-Bouncer: Keep ActionAcceptHeld's full cell held; a held round is a knock-off, which the overview's Autonomy section already says is the only thing reaching the operator at full, and changing the accept verb's enforcement is outside this task.
