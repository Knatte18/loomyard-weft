# Settle study decision 2, Weaver OK over unrelated gate failures

`stencil-shared-c-followup-992085` · Note · enhancement, weaver, stencil

Decision 2 of docs/research/one-instruction-per-job.md asks whether a Weaver batch may report OK over a batch-gate failure its cards did not cause, as a Webster fork does, with each such failure listed. The study recommends yes.
The stencil-shared-code-rules run kept Weaver stricter: a batch is recordable only when its report is OK and every gate passed (internal/weaverengine/strand.go). The Weaver batch prompt now states that rule and its reason.
Adopting the recommendation would change Weaver's verdict logic and the status bullet of weaver-template-batch. The operator decides whether it should.

The arbiter of run stencil-shared-code-rules left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Keep the diff. Weaver stays stricter than Webster: a batch reports OK only when every gate passed, as weaver-template-batch states with its reason. Making Weaver report OK over failures its cards did not cause would change internal/weaverengine's verdict logic, which goes beyond this task's goal of stating each rule once.
