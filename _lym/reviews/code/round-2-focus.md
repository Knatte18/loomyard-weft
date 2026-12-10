---
round: 2
focus:
  - "internal/battencli/cli.go ensureParentDobby and internal/battencli/wire.go dobbyReading: for a task whose parent is a root-driven beam, does the liveness check, the start call, the named way forward and the dobby state read target the driving worktree (hubgeom.DriverOf, the prime when empty) while the owner and landing-hold checks still use the run's own parent?"
  - "internal/orchcli/rolerequests.go releasedRunSettings and its parentOf map: does the driving orch's prompt include the request-mail pointers of runs under a root-driven beam, including tasks with no status resolved through the board?"
  - "internal/boardengine/owners.go AdoptSubject and its callers' refusal wording: does an owned-elsewhere refusal for a task under an open root-driven beam name the self-driven beam above or root, never the root-driven beam itself?"
  - "internal/loomcli/pawlwiring.go Beam-Await StopDobby/StartDobby/DobbyLive and the notices in internal/pawlengine/beamawait.go: for a root-driven beam, can a driving dobby found down be brought back, do the posted notices claim a restart that happened, and does every named `lym beam start` command name a worktree that command accepts?"
  - "internal/dobbyengine describer step (describe.go) against landBeams in land.go: is a root-driven beam's change description rewritten after member landings by the driving dobby?"
---

Each entry targets a site where the run's parent and the run's driver diverge for a root-driven beam, the central contract of the change.
