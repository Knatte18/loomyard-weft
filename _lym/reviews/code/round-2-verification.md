---
round: 2
entries:
  - key: records-branch-named-after-author-branch
    status: closed
    finding: F1
    reason: "3c0b5921f and f4c97273c add RemoveReviewPair and RemoveOrphanPair routing in pairteardown/leftover.go with Local: true, so no origin push runs, plus the lym pr remove verb and a tier1 test asserting origin's records refs unchanged."
  - key: prreview-tests-hand-write-github
    status: open
    reason: "No fix commit touches it; the fixer report marks its finding F2 deferred, and F2 is not among the findings reported fixed."
---
