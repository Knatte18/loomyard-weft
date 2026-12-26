# Halt an evaluation run whose branch changes a repository path

`goal-evaluation-followup-0364af` · Task · enhancement, darn, loom, profiles · running · Code-Burler-Review

A run of the profile `evaluation` is told to change no file and commit nothing, and nothing checks it.
The profile runs no Code-Review round, so a commit the evaluator makes would land unreviewed.
A run with `darn.dossier` on already halts in that case, through `DossierFileDeps.ChangedPaths` in internal/loomshed/dossierfile.go.
That row does not run for an evaluation, so the same halt needs a darn setting of its own and a check on a row an evaluation runs.
It was left out of the task `goal-evaluation` because its entry asks for an ordinary task with a shipped brief and names no such check.

The arbiter of run goal-evaluation left this work outside the run when it ruled finding F9 of round 1 at Code-Bouncer: Accept the gap: the shipped instruction to change no file and commit nothing is the only guard in this task, and the evaluation profile stays as it is.

`goal-evaluation` must land first: it makes the profile `evaluation`, which the main branch does not have yet.
