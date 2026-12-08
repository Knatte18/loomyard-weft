---
round: 1
focus:
  - "internal/gatecli/farmdotnet_integration_linux_test.go farmRunOf: when the farm attempt crashed, is the local rerun's record able to pass the packages test's verdict check, in particular `verdict.RunDir == filepath.Join(rig.prime, farmDotnetDir)` and the Command string, or does the logged-crash path still fail the test on a check that only a farm run meets?"
  - "farmRunOf's crash branch: does the gate write the rerun record with the same CallID and `Rerun` set, after the farm attempt, so the `index == len(call)-1 || !last.Rerun` test and the choice of the last record match how the gate records a crash rerun (internal/gateslot/runlog.go, the gate's rerun code)?"
  - "rig.gate grouping by the latest record's CallID: is CallID set on every record a tier0 call writes, including the farm attempt and a refused call, so the slice cannot be empty or mix calls; and does the second loop iteration's call exclude the first call's records?"
  - "Packages test, run 2 after a crashed run 1: does the gate send dependencies before the command runs, as the change description claims, so run 2 still sends nothing and the farm's package folder check after the loop still holds?"
  - "Decision record asks that a non-crashed farm attempt still pass on the farm: confirm both tests keep that requirement (attempt == verdict when RunnerCrash is empty) and that the umask test's dropped Host and record checks are covered by farmRunOf, judged under the rubric's Loosened checks bullet with the decision record as the license."
  - "Change description and commit message claims (cause of the crash in the SDK's dotnet.dll under load, also seen off-farm in TestGateRedFirst_Dotnet; merge danger two-way, blast radius tests): check each against the diff and the evidence the description names."
---

The diff changes two integration tests only, under a decision record that rules out a test seam.
The main risk is that the crash branch the change adds is unreachable as written,
because the verdict check still asserts farm-only fields on a record from this machine.
