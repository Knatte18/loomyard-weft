---
round: 2
focus:
  - "internal/gatecli/farmbeside.go (expectedFarmSkips, listsFarmSkips), runFarm in internal/gatecli/farmroute.go and the run record in internal/gateslot/runlog.go: which farm records may decide which tests of a package are expected to skip, given that a run of another gate key leaves tests marked `//lym:only finalize` out with `-skip` (TestPeerLinkFlows and TestFarmWorktreeFlowsOnOneLiveFarm carry that marker)? Settle it over a sequence of runs of different gate keys, including records that hold no information on what was held back, and check that the docstrings, internal/gatecli/farmdoc.go and _lym/landing/summary.md say what the code does."
  - "internal/gatecli/farmskips.go (withLocalRun, runSkippedHere, missedSkips, countLocalOutcomes), internal/gatecli/counters.go and report in internal/gatecli/run.go: for the tests the farm skips, does each way a tier ends pass only when every such test ran somewhere, name the machine a skip really happened on, and count correctly, also when a call runs each test more than once (`-- -count=3`)?"
  - "internal/gatecli/farmbeside.go (besideFarm), rerunOnFarm in the farm route, acquireSlot and tierSite in internal/gatecli, and gateWaiting in internal/loomcli/reviewstatus.go: while local tests run beside the farm run, are the status shown, the slot holder, the farm lease and what a re-run on the farm reads from the worktree as the code comments, internal/gatecli/farmdoc.go, docs/gate-farm.md and _lym/landing/summary.md describe them?"
---

The focus follows the places where this round's changes are likely to add new text: the record that decides the expected list, the merge of the farm's and the local outcomes, and what happens while both run at once.
