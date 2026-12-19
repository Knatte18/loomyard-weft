---
round: 2
focus:
  - "internal/gitrepo/trackingwrites.go, updateTrackingRefInProcess, with its caller-supplied sha path through UpdateRemoteBranchLeasedUnderHeldLocks in internal/gitrepo/ownbranch.go: for every sha a caller can pass that the guard admits, including upper-case hex, are the bytes written to the ref and the reflog the bytes git update-ref would write?"
  - "internal/gitrepo/trackingwrites.go, appendReflogEntry and the decline path back to git in moveTrackingRef: can any failure after the reflog line reaches the file lead to a second entry for the same move?"
  - "pattern/PATTERN-gitrepo-client-boundary.md, its opening summary, its git-dir write bullets and the sentence that begins `Each such method is pinned in`: do they agree with the PATTERN.md index line and with which methods cmd/lym/gitrepoboundary_test.go pins?"
---
