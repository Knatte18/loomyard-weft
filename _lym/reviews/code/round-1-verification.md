---
round: 1
entries:
  - key: clone-writes-gc-keys-outside-housekeeping
    status: closed
    finding: F1
    reason: "0580d9013: cloneRepo passes gitrepo.CloneQuery{} with the comment gone, CloneQuery.Config and its --config loop are deleted, the summary has no CloneQuery bullet, and Topology.Add still calls disableStoreAutoGC"
---
