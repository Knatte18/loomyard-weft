---
round: 2
focus:
  - "internal/fabricengine/pairbranch.go, `originOwnBranch`: does a remote removal of a pair made under another machine's prefix still go ahead when origin holds a second branch of the slug under a different prefix, and does the read touch only the slug's own pair names?"
  - "internal/fabricengine/remove.go `Topology.RemoveRefusal` and internal/pairteardown/teardown.go: does the probe that runs before the pair's session ends make the same own-origin read as a remote removal, so a removal that passes the probe cannot refuse with origin_unread afterwards, and do the comments at both sites still state the truth?"
  - "internal/fabriccli/cli_test.go: is the no-into clone case held by the clone flow test rather than a separate top-level test, and does the merged case still fail when the no-into default breaks?"
  - "_lym/landing/summary.md `## Merge danger`: does the `**Door:**` line match what the diff does, given that a remote removal now emits a follow-up job deleting the slug's own code and records branches on origin?"
---

Focus covers the surfaces whose fixes round 1 calls for.
The decision-class items about the budget row and the timing method belong to the run's parent and are not listed.
