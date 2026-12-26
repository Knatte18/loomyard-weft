---
round: 2
focus:
  - "In internal/gatecli/farmroute.go, runFarm and rerunOnPeer: for a finalize call that prefers the farm, follow every end of a farm attempt and of its rerun on a peer (pass with skips that can or cannot be selected for a rerun, failure, no verdict, shortage, farm fault, farm gone). Does each end that this machine could still settle run here rather than fail as a code failure, while kept-off language rows and calls placed on the farm alone still never run here?"
  - "In the same paths of internal/gatecli/farmroute.go: when a run reaches this machine after more than one farm attempt, are the tests the farm skipped in every attempt still run here or counted as run nowhere, also when the local slots, the build or the attempt is refused?"
  - "In internal/gatecli/farmroute_integration_linux_test.go and the TestPlacement rows: is a farm lost in the middle of a finalize run with no peer left (rerunOnPeer's way to running here) reached by a test that would fail without that branch?"
---
