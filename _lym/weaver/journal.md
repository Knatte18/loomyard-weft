## Batch 01-gatecli-rig, attempt 2

Card 1 is committed. internal/gatecli's test lines after it are 25301, the same as at the merge base ee8554667, so later cards' ceilings count from there.
The before figures are in .scratch/test-cut-gate-report-figures.md (not committed).
The portable rig is internal/gatecli/rig_test.go; the Linux farm rig and farm helpers are in farmrun_integration_linux_test.go.
The card gate does not run the farm and .NET tests marked for other keys; after a change to their rig, run them with the -run filter the gate names (they passed after card 1).
The farm runs can wait several minutes for slots.

Reads:
- `internal/gatecli/rig_test.go`: gate runners, scenarioHub, scopesHub, detachRig, fixture seeders, requireSlotsFree, setGateKey
- `internal/gatecli/farmrun_integration_linux_test.go` lines 110-720: farmRig, newFarmRig and the farm helpers moved from the other farm files (dotnetFarmRig, peerLink setup methods, sshPairing, runTierShell, runBuildShell)
