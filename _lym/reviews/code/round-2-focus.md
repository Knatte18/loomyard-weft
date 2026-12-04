---
round: 2
focus:
  - "`internal/farmserve/runsession_integration_linux_test.go` `TestRunSession`, with `runFarmAttempt` and `layOutTree`: does a test hold that the dependency streams the caller writes, own language first and then each `ExtraDependencies` entry, including an own-language stream of 0 bytes, land in each language's own cache with the tree laid out intact?"
  - "`_lym/landing/summary.md` `## Design decisions`, on failures of an extra language's toolchain or dependencies: do its claims match both sides, namely `internal/gatecli/farmchoice.go` `farmDependencies` (including the `MaxFrameBytes` check), `internal/farmserve/connection.go` `beginProvision` and `internal/farmserve/provision.go` `machine.provision`?"
  - "`_lym/landing/summary.md` `## Verification` against the amended board entry's request for whole farm proof runs after the change is committed: what was run, with which lym build, and do the reported .NET fixture test outcomes carry a sign that the commands reached the changed path?"
  - "`internal/gateslot/config.go` `decodeConfig`, `internal/gatecli/farmchoice.go` and `internal/farmserve/unpack.go` `writeEntry`: what happens to a farm run when `gate.farm.toolchains` names one language more than once?"
  - "`docs/gate-farm.md` on what is left out when this machine lacks a toolchain or some cached dependencies, and the farm passage of `docs/overview.md` on provisioning and `gate.farm.toolchains`: do both match `packageArchive`, `runFarmAttempt` and the provisioning code?"
  - "`internal/gatecli/farmchoice.go` `farmDependencies` frame-cap refusal, and `internal/farmserve/provision.go` `machine.provision` staging removal with its tests in `internal/farmserve/update_test.go`: does the message describe the counted dependencies, and is every stream's staging directory removed as the function's doc says?"
---
