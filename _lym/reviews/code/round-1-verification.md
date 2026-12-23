---
round: 1
entries:
  - key: branch-delete-gate-equal-tree-as-landed
    status: closed
    finding: F1
    reason: "3561eb517 leaves LandedOn empty under LandsByAncestry at removalTaskBranch, removalOwnBranchActions and teardownTaskDelete and carries it on both teardown jobs; 4464ce747 sets it in readUnderLock via mayBeBeamMergeTask, which also keeps the branch when the beam's record is missing or unreadable"
---
