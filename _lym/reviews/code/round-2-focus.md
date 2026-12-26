---
round: 2
focus:
  - "internal/gateslot/baseline.go, foldCPU, and its readers cpuBasis and the judgment in internal/gatecli/ratchet.go: in every path that keeps, lowers, raises or settles a CPU baseline, do the stored CPU time, its source and its CPU count describe the same measurement, including a kept time that had no count, and do the CPUCounts doc comments and TestPackageBaselines say what the code does?"
  - "internal/gatecli/ratchet.go, confirmed: for every mix of git-call, sleep-second and CPU-time rises on a WSL farm, with a re-run on an idle or busy machine, does each rise end as confirmed, lone, loaded or unconfirmed as the function's comment says, and does CostFindingLine state truly whether every rise was measured again?"
  - "lymnet/peerengine/windowshost.go, Update-LinuxCpus, Update-Preference and Set-LinuxCpus in the Windows feed script: after a feed is killed while the farm is held, does a new feed lift the hold whatever the gaming settings then name, and do docs/gate-farm.md, lymnet/peerengine/doc.go and the farmGamingFunctions comment say when the script runs as root inside the distribution?"
  - "lymnet/farmserve/runsession.go, runCommands and currentCPUs, with lymnet/farmwire/doc.go: what CPU count does a RunResult carry when either the reading before or after the run fails, and does the wire doc claim no more than those two readings can show?"
  - "Texts describing behaviour the change moved: internal/gateslot/template.yaml, internal/gateslot/config.go, internal/gateslot/doc.go and docs/overview.md on the parallel of a tier with no tier_parallel entry, and pattern/PATTERN-daemon-wakeups.md on what a Windows feed round spawns: do they match the code, and does any other text still describe the old behaviour?"
---
