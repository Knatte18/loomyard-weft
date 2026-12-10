# Hold back the held-agent notice while an answerer works on its question

`held-notice-during-answerer` · Task · bug, loom, creel, dobby · running · Code-Burler-Review

## Seen (2026-12-10)

The darn writer of `ts-gatecli-task-gate` asked its parent a question (#7030), ended its turn and was held.
The autonomy module started an answerer for the question.
Loom's shuttle notice "ended a turn without its output files and is held" still went to the autonomy module,
which forwarded it to the orch as a `run-post` with verdict `orch` (#7032, 08:57:21).
The answerer posted its reply three seconds later (#7033, 08:57:24).
The orch got a stop to settle that the answerer was already settling.

## Idea

While an answerer is working on a run agent's marked question,
the autonomy module holds back loom's "held, waiting on its question" notice for that agent.
It forwards the notice only if the answerer times out or fails and the question goes to the orch.
