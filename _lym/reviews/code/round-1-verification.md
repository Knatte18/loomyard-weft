---
round: 1
entries:
  - key: ref-read-after-release-redecodes-index
    status: closed
    finding: F1
    reason: "4f5418430 and a932ec5a0: readGoGit no longer levels the index up front; prepareLookup does it on the first lookup of all five checkoutStorage methods, HeadDetached is polled in the IdleStore test, and the docs say so"
---
