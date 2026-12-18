---
round: 2
focus:
  - "Farm-skip count on every exit of a whole-tier local rerun after a farm attempt (rerunAfterFarm and runFarm in internal/gatecli/farmroute.go, tierResult in internal/gatecli/tierrun.go): does each exit, including a failed slot acquire and a failed build, carry the farm's skipped count into the closing line, and does the unrun count include only the farm-skipped tests, not other tool skips of the local run?"
  - "Landing gate (finalize in gateslot/tiers.go) when the first farm attempt's skips are not movable and the run is rerun on a peer (rerunOnPeer in internal/gatecli/farmroute.go): can the gate pass with farm-skipped tests that ran on no machine, and does _lym/landing/summary.md describe what the gate does in that case?"
  - "Paths that close or summarise a farm-routed call and were not traced earlier: the detached runner's relay to a joined call, card-verify, and run records with `lym gate report`. Does each show the farm-skip closing line, or is there a reason the diff leaves it out?"
  - "docs/gate-farm.md on farm-skipped tests: does it describe the closing line that counts the farm-skipped tests and those that did not run on the hub's machine?"
---

Round 2 focus after round 1 CONTINUE.
