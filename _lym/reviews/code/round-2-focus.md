---
round: 2
focus:
  - "In internal/dobbyengine/nudge.go (carryNudge, nudgeFirst, nudgeOutcome), under which conditions is a nudge settled, kept, dropped or handed on? Settle it for agent activity at the same row visit, an idle and an overrun stall at one visit, a failed run state read, a halted child and a row change."
  - "In internal/dobbyengine/nudge.go and its caller knockOffRun, is the nudge's reply wait right across pauses, machine sleeps and a change of the run's autonomy level while a nudge stands?"
  - "Do the doc comments in internal/dobbyengine, the nudge paragraph in docs/overview.md, the dobby line list in contracts/orchrole/orch-role.md and _lym/landing/summary.md describe the settle and hand-on behaviour the code has?"
---
