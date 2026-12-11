# Exit note on the fresh restart after a late resume refusal

`orch-exit-resume-followup-299ff4` · Task · enhancement, orch · running · Code-Burler-Review

When an orch left in its pane is resumed and the session refuses the resume only at its first turn end, the watcher restarts it through OrchRestart.Fresh with an empty launchNote. The orch then comes back without the note that tells the operator how to end a beam or the hub. To carry the note there, the watcher has to know that the session it replaces came from an exit relaunch. A closure variable in internal/orchcli/watch.go does not survive the watcher's re-exec onto a new binary, so a durable form needs a new orchengine.State field, and ResetForFreshLaunch must decide whether to keep or clear it. The run left this out because the board entry asks only for the note on the exit relaunch's own launch.

The arbiter of run orch-exit-resumes left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Accept the gap. The exit note joins the exit relaunch's resume and its missing-transcript fresh fallback, as the board entry asks. The watcher's later fresh restart after a refusal seen at the first turn end stays the shared existing path and carries no note, as before this change.
