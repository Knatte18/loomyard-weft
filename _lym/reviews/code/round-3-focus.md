---
round: 3
focus:
  - "internal/dobbyengine/tidy.go countLandings and the DobbyLandings list built in internal/beamcli/dobbydeps.go: dobbyParentRuns now keeps every run whose driver is the dobby's worktree. Settle whether a self-driven beam's dobby that drives a root-driven beam appends that root-driven beam's member landings to its own LandedSinceDescribe. If it does, settle whether its describer then rewrites its own change description over landings that merged into the other beam."
  - "internal/dobbyengine/describe.go describes and the describer step: settle whether any dobby rewrites a root-driven beam's recorded change description after a member landing. If none does, settle whether the decision record or the change description names that as an accepted gap."
  - "_lym/landing/summary.md, the `Two gaps` bullet: settle whether every gap it lists is still open in the committed code. Check in particular whether a down driving dobby in Beam-Await is now brought back up, and whether its notices name a start command that `lym beam start` accepts."
---

The open thread is the describer for root-driven beams.
It has two parts: the missed rewrite, and the misattribution of landings that the widening of the driven runs introduced.
The change description's list of gaps should also be checked against the code.
