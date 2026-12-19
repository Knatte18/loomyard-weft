---
round: 2
focus:
  - "In cmd/testtiming/redundancy.go (runRedundancyCapped, runPackageTimings) and internal/proc/memorycap.go and memorycap_linux.go: when any process in the capped tree is killed, the capped process or one it started (the timing go test run, a coverage go build), is the kill reported with a non-zero exit, and can a report built from partial results still be spliced into the tracked file?"
  - "In the callers of proc.RunMemoryCapped, among them cmd/testtiming/redundancy.go and internal/testcover/runner.go (runTestBinary): does each handle every value the function returns, and does its doc comment in internal/proc/memorycap.go say what each value means?"
  - "In cmd/testtiming/redundancy.go#runRedundancyCapped: when the outer process alone receives SIGINT, SIGTERM, SIGHUP or SIGKILL, on a host with a capped scope and on one without, does the capped measurement end with it and free the machine-wide lock and its gate slot?"
  - "In cmd/testtiming/main.go (package doc), the redundancyRunMemory comment in cmd/testtiming/redundancy.go and _lym/landing/summary.md (the cap statements, the Check by hand step, the account of tests not run, among them TestSpawnObservability_ProductionSpawnsAreLogged in cmd/lym): does each claim match what the code does on a host that cannot cap a scope as well as on one that can?"
---

The focus covers the reporting of kills, the lifetime of the capped run, and the claims the change makes about its cap.
