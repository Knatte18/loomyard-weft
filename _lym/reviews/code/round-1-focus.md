---
round: 1
focus:
  - "internal/dobbyengine/piecer.go: does a stale stop (its run moved on) get dropped before any piecer starts, and does each stop get its own piecer without a shared wait?"
  - "internal/dobbyengine/piecer.go, internal/stopclass/actions.go: does every piecer verb (resume, respawn, creel nudge, goto, hold) ask stopclass.Decide on its settlement-table row, with no level comparison outside internal/stopclass?"
  - "internal/dobbyengine/piecer.go, internal/hubevents use: is each piecer call recorded as a hub event with actor piecer and class lym-settle, naming run, stop, call and why, and does a failed write never fail the caller?"
  - "contracts/stencils/beam/beam-template-piecer.md: does the stencil forbid content and design calls, require escalation to the orch on doubt or a cross-run stop, and exclude stops the arbiter could not settle?"
  - "internal/agentconfig/config.go, template.yaml, internal/dobbyengine/config.go: is the piecer model a config key read by the dobby, default Haiku 5.5 under 100k context, upgradable to Sonnet by config alone, and named through configengine's key-name helper?"
  - "contracts/orchrole/role-autonomy.md against D9's table: does every call row (arbiter, tackler, piecer, orch including note triage until full-triage-agent) match the record, and is the knock-off term used in place of severe halt?"
  - "internal/dobbyengine/severe.go, runnotice.go, internal/beamcli/dobbydeps.go: does the diff keep run notices and chases going to the orch below full, and are the dobbydeps changes within scope?"
  - "internal/dobbyengine/piecer_test.go, internal/shuttleparity/producers_test.go, internal/stopclass/stopclass_test.go: test economy, tautological expectations, and whether the diff loosened any existing assertion."
---

Round 1 focus: the piecer's spawn and drop-stale path, settlement-row gating, event recording, the stencil's limits, the config key, and the orch role seating.
