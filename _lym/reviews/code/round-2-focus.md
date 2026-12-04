---
round: 2
focus:
  - "internal/gatecli/farmroute.go, rerunAfterFarm: it runs the call's build before the local rerun of a shared_build tier. Does a test of internal/gatecli fail if that build call is removed, what happens and what is recorded when that build fails, and does the printed line describe a tier whose farm attempt already ran?"
  - "internal/gatecli/farmattempt.go, farmRunRequest, against the local build in internal/gatecli/build.go: which environment does a farm build see compared with a local build, including the tier's own env, test-cache GOFLAGS and dropped session-bus names, and do the code, its tests and its comments agree?"
  - "internal/gatecli/farmattempt.go, runFarmAttempt, and internal/gatecli/tierrun.go, finishTierRun and runnerCrash: when a farm build times out or crashes, what do the printed lines and the rerun cause say failed, and do the docs state that behaviour?"
  - "internal/gatecli/farmroute.go, farmBuild and rerunOnFarm: each farm run of a shared_build tier carries the whole build. Do internal/gatecli/doc.go, docs/gate-farm.md, docs/dotnet-hub.md, internal/gateslot/template.yaml, pattern/PATTERN-gate-slot.md and the change description state how often the build runs and where, consistently with the code?"
  - "internal/gatecli/doc.go, the farm build, placement history and summary-line passages, against internal/gateslot/chooser.go, newRunHistory: do they say correctly what a farm record's wall and a local record's wall hold for a shared_build tier, and which runs of such a tier stay on the hub's machine?"
  - "_lym/landing/summary.md, ## Merge danger: do the Door and Blast radius lines match the diff, given that internal/farmwire changes TierCommand and ProtocolVersion, which the separate lymfarm binary reads?"
---
