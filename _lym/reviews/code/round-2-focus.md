---
round: 2
focus:
  - "internal/dobbyengine/runstall.go readRunningStalls, the branch for a run that is at work: settle whether a row-overrun stall already chased is chased again or posted as a knock-off on later ticks while the run stays at work, at AutonomyFull and below, and whether the tests probing that case would fail if it were."
  - "internal/dobbyengine/knockoff.go liftStall, lastChase and chaseStall, and internal/dobbyengine/pausestall.go readPauseStall: settle whether a stall that was chased, then held by any pause (lym-set, hub-wide or chosen), is chased again one interval after the pause lifts while it still stands, and whether a lym pause stall held by an overlapping other pause is released when that pause lifts."
  - "internal/dobbyengine/knockoff.go coverStall with the chase-wait handling: settle whether a stall under an orch wait still suppresses the chase of other, unwaited stalls at the same place, such as an agent question at a row with a waited verify stall."
  - "internal/tenderengine/pause.go Pause and internal/hibernateengine/wake.go holdRuns: settle whether every pause that lym sets itself carries a lym reason and whether a pause an operator or the orch sets over an existing live entry no longer reads as a lym pause."
  - "contracts/orchrole/role-chases.md, contracts/stencils/autonomy chase stencils, internal/beamcli/chasewait.go, internal/dobbyengine/template.yaml and doc.go: settle whether each text a reader sees agrees with the code on repeated chases, the wait verb, the quoting of a stall key that holds a pipe character, and the post after the second chase."
  - "internal/dobbyengine/runnotice.go runNotices: settle whether the child of a run whose batten status is paused, with no pause covering the run, receives the dead-driver notice."
---

Focus for round 2 targets the areas the gating round-1 findings touched.
