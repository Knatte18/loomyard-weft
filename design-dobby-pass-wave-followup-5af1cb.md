# Skip probe passes for llm-driven running and spent-halted children

`dobby-pass-wave-followup-5af1cb` · Task · enhancement, dobby, batten

Depends on: [`dobby-runs-in-process`](design-dobby-runs-in-process.md), [`hubforge-batten-beam-board-fab`](design-hubforge-batten-beam-board-fab.md)

The dobby skips a probe-tick pass only for a running child under a held Go driver lock. Two other unchanged states still start a three-process pass every probe interval. The first is a running child under an llm driver, which holds no Go driver lock. The second is a halted child whose revival this episode is already spent and whose binary re-step is not due. Skipping these needs two process-free readings in the dobby's run listing, one for a live llm driver and one for a spent revival with no due re-step. Neither reading exists today. The ruling on F4 accepted the narrowing and left this work out of the run.

The arbiter of run dobby-pass-wave-cpu left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Accept the narrowing. The skip covers the running child under a held Go driver lock, the template default driver. The other unchanged states keep their probe passes in this run.
