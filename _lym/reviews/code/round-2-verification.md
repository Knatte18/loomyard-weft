---
round: 2
entries:
  - key: finalize-up-to-date-branch-narrows-tiers-1-2
    status: closed
    finding: F1
    reason: "Commit 74d20cb8b (with gatecli follow-ups 85b0f7fde and 0824e9307) leaves narrowedGate in internal/landingshed/finalize_narrowing.go with only the tier0Base condition; the mergedUpToDate case, overDiff, treePasses, PassesOnTree and DiffCall are gone (grep finds none), and the touched packages build and vet clean."
---
