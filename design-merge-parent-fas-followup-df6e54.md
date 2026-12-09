# Fast-forward a beam only behind its parent at landing

`merge-parent-fas-followup-df6e54` · Note · enhancement, landing, pawl

The merge-in task of a beam whose tip is an ancestor of its parent lands by a true merge commit: the single landing merges with NoFastForward (internal/landingshed/finalize.go) and the queue landing always writes a new commit (internal/fabricengine/landingchain.go). The run merge-parent-fast-forward kept that and corrected its claims, since building a fast-forward reaches into every landing path. A later task could let Finalize fast-forward the beam branch for such a beam, under the parent lock, after checking whether the change description committed on the task branch allows a pure fast-forward at all.

The arbiter of run merge-parent-fast-forward left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Option (a): keep the merge commit a beam only behind its parent gets at landing; the fixer drops every fast-forward claim (internal/beamcli/doc.go:194, internal/beamcli/mergeparent.go:32, internal/beamcli/cli.go:283-284, the change description) and says the landing brings the parent in by a true merge commit, as for any merge; the record's 'a pure fast-forward when the beam is behind' clause is read as not built and not required.
