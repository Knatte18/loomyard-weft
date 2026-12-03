---
round: 1
focus:
  - "internal/orchcli/start.go and internal/orchengine: trace every writer of orchengine.State's SessionID, Strand and RunDir (including the clear near the abandoned-session path, ResetForFreshLaunch, adoptStrand and the watcher's recordSessionID) and settle whether RunDir can ever name a different launch than the one that ran the recorded SessionID, or be dropped while that session is still resumable."
  - "internal/shuttleengine run directory lifetime: follow the orch's recorded run directory from launch through stop, dead strand, reboot and restart, including strand removal and orphan sweeps run by other starts in the same worktree before the orch resumes, and settle whether the directory and its account record still exist when resumeOrch names it."
  - "internal/shuttleengine/run.go and rundir.go: settle whether the sweep's keep comparison matches the path form that State.RunDir and Spec.ResumeRunDir carry, and whether any other cleanup between the sweep and Prepare's read of the account record, including start retries and the second resume after a SessionHeldError, can remove or alter that directory."
  - "Resume launch against the account record: follow Spec.ResumeRunDir into Prepare and settle how a resume behaves when the named directory is missing, unreadable or empty (older state file), and whether the resumed launch's own new run directory records the account so the next resume stays on it."
  - "_lym/landing/summary.md against the diff: check its claims, the Merge danger door and blast radius (the shuttle sweep and the persisted orch state both change), the package docs and doc comments for accuracy, and the Root-Cause trailers against the defects the diff removes."
---

Seed focus for round 1.
The task asks that the orch's resume name the run directory it reattaches to and that the orphan sweep keep it,
so the entries follow that directory's recorded path and its lifetime.
