---
round: 1
focus:
  - "lymnet/farmcaller/nugetrestore.go and dependencies.go (hasCurrentRestore, RestoreProjects): does every restore that succeeds leave the project read as restored, and every failed one as unrestored? Settle a project with a moved obj directory, several projects in one directory, project references, a lock file written or left by a failed restore, Error-level entries in the assets log of a restore that exits 0, and the os.Chtimes step."
  - "internal/gatecli/farmchoice.go (placeTier, farmDependencies, restoreProjects): does every way a call can be pinned to the farm (--host farm, beam.gate_host: farm, a wait on peers alone) refuse on a failed or timed-out restore, and every other call run here with the cause printed once? Also settle cancellation, the bound the restore shares with the dependency gathering, later tiers or a second placement repeating a failed restore, the restore running outside any slot, and whether any other path to the farm skips the restore."
  - "Every dotnet process a gate starts on the hub's machine, including the new restore (which takes e.env), the build step, each tier, vet and guard runs and card-verify: does each get DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=true and the build-server switches, and can a tier's or build's env override it against what internal/gatecli/doc.go and docs/dotnet-hub.md say?"
  - "internal/gatecli/failurereport.go (errorLines, addErrorLine) and counters.go (vstestCounter): on real MSBuild output, do the distinct lines name each of the three NU1008-style errors, given that the cap keeps the last lines and trimmed duplicates alone are merged? Check the report's line bound and the other readers of Unparsed, and whether restoreFailure's separate pattern and uncapped one-line join agree with these."
  - "internal/gatecli/farmdotnet_integration_linux_test.go and farmchoice_test.go: do the changed tests still check what their names say (the lock-file-alone claim), and do any tests cover the new branches: pinned refusal against local fallback, the Error-log assets file, and the touched assets file after a no-change restore?"
  - "Claims in docs/gate-farm.md, the farmdoc.go comment, internal/langtable/languages.yaml and docs/research/csharp-farm-trial.md with its README line: does each match the code and the study's figures, including what is marked acted-on while the audit switch's effect is unmeasured?"
---

Seed focus drawn from the diff's four fixes against the decision record's four faults.
The record's added decision waives the restore measurement in this run.
