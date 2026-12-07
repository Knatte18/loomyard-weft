---
round: 2
focus:
  - "internal/autonomyengine/held.go#holdHeldRound and relay.go's relayRecord.Held: after a failed hold, a failed held line or a crash between the record write and the hold, is the run still held and reported to the operator?"
  - "internal/autonomyengine/release.go (planReleases, reaches, release, releaseDrafts): do the written depends_on lists avoid board cycles through project members, keep edges other writers added, and name no task whose release was dropped or parked?"
  - "internal/dobbyengine/triageagent.go (markTriageListed, sweepCandidates): can a note left waiting, parked or un-skipped be swept again, and what bounds how often?"
  - "Do internal/heddleengine/board-policy.md, glossary.md, contracts/stencils/autonomy, contracts/stencils/beam and role-autonomy.md agree on which of bundling, release and depends_on belongs to lym, the triage agent and the orch under full autonomy?"
---
