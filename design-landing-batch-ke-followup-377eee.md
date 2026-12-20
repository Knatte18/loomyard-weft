# Batch the landings that still land ahead of waiting runs

`landing-batch-ke-followup-377eee` · Task · enhancement, landing, loom · draft

Depends on: [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md), [`landing-batch-keeps-place`](design-landing-batch-keeps-place.md), [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md), [`remove-card-ranged-references`](design-remove-card-ranged-references.md)

A landing that takes or drops a pull request, and a run whose fixer change its pre-verify did not judge at the task head, still land alone while other live runs wait in the landing queue.
Each waiting run then has to merge the moved parent and run its landing gate again.
The landing-batch-keeps-place run accepted these paths as exceptions, because batching them needs a design that fixing the no-failed-run batch gate did not cover.
This task takes such landings into a batch, or has them wait behind the queued runs; its plan picks which, per path.

The arbiter of run landing-batch-keeps-place left this work outside the run when it ruled finding F5 of round 1 at Code-Bouncer: Accept as exceptions to Goal point 2 the three paths that still land alone while live runs wait: a landing that takes or drops a pull request (mayLead, landsAtOnce and dropsBeamRecord in internal/landingshed/finalize_batch.go), a run whose fixer change this pass's pre-verify did not judge at the task head (decideLead), and a failed landing-queue read in othersQueued (internal/landingshed/finalize_queue.go). The fixer adds a 'Remaining solo landings' line to _lym/landing/summary.md naming the three, and builds no batching for them.

`othersQueued` is not on the main branch yet: it comes with landing-batch-keeps-place, so read the code after that task has landed.
