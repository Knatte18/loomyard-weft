---
round: 1
entries:
  - key: empty-prefix-hides-foreign-run
    status: closed
    finding: F1
    reason: "421f0ef20 cuts the slug after its last / in OriginOnlyBranches and adds the no-prefix test call; 4b7bb3a17 runNeed keeps a branch of no ledger entry whose name ends in a standing or foreign-owned slug"
---
