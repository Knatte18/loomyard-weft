---
round: 3
focus:
  - "In internal/gitrepo/trackingwrites.go, updateTrackingRefInProcess: for each new value its callers can pass, the all-zero sha included (UpdateRemoteBranchLeasedUnderHeldLocks in internal/gitrepo/ownbranch.go checks it only with validSHA, and moveTrackingRef in internal/gitrepo/pushdestination.go forwards it), does the call leave the ref and reflog as `git update-ref -m` would, as PATTERN-gitrepo-client-boundary requires of an in-process git-dir write?"
---

The question covers the opening guard of the in-process tracking-ref write and the fallback to git that it controls.
