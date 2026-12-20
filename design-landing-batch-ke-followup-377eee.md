# Batch the landings that still land ahead of waiting runs

`landing-batch-ke-followup-377eee` · Note · enhancement, landing, loom

A landing that takes or drops a pull request, and a run whose fixer change its pre-verify did not judge at the task head, still land alone while other live runs wait in the landing queue.
Each waiting run then has to merge the moved parent and run its landing gate again.
The landing-batch-keeps-place run accepted these paths as exceptions, because batching them needs a design that fixing the no-failed-run batch gate did not cover.
This note is for the work to take such landings into a batch, or to have them wait behind the queued runs.

The arbiter of run landing-batch-keeps-place left this work outside the run when it ruled finding F5 of round 1 at Code-Bouncer: Accept as exceptions to Goal point 2 the three paths that still land alone while live runs wait: a landing that takes or drops a pull request (mayLead, landsAtOnce and dropsBeamRecord in internal/landingshed/finalize_batch.go), a run whose fixer change this pass's pre-verify did not judge at the task head (decideLead), and a failed landing-queue read in othersQueued (internal/landingshed/finalize_queue.go). The fixer adds a 'Remaining solo landings' line to _lym/landing/summary.md naming the three, and builds no batching for them.
