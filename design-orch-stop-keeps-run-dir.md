# lym orch stop keeps the orch run directory until its resume

`orch-stop-keeps-run-dir` · Task · bug, orch, shuttle · running · Code-Burler-Review

## Seen (2026-12-03)

`orch-resume-no-run-dir` made the resuming start's own orphan sweep spare the orch's recorded run directory.
Another start's sweep can still remove it first, for example after `lym orch stop` removes the strand while the run still reads running;
the resume then picks an account afresh.

## Idea

Keep the directory until the resume: `stopOrch` (`internal/orchcli/stop.go`) marks the orch run stopped and interrupted through shuttle,
so the stopped-and-resumable keep in `sweepOrphans` (`rundir.go`, the `runOutcomeStopped` branch) spares it.
