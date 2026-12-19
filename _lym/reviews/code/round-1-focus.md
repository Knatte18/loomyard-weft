---
round: 1
focus:
  - "internal/gitrepo/trackingwrites.go updateTrackingRefInProcess against `git update-ref -m`: list what git does on a ref update (hooks such as reference-transaction, ref backend, packed-refs lock and contents, unchanged-value updates, reflog creation, file modes) and settle for each whether the in-process path writes the same or declines"
  - "trackingwrites.go refWriteSettingsInProcess and identityPart: do the config and environment inputs it reads (precedence between keys and scopes, includes, identity cleaning, committer date and timezone, the environment the git runner would have passed) match what the replaced git call would have used on this handle, wrapped and git-dir handles included"
  - "trackingwrites.go setUpstreamInProcess and mayHoldBranchSection: are the bytes, file mode and lock behaviour those of two `git config` calls for every config shape and ref name that reaches SetBranchUpstream, its other callers included, and what does a concurrent or failed write leave behind"
  - "Lock ownership and failure paths in both writers: when the lock is closed, renamed or removed, can a failure leave a reflog entry, a lock file or a partial write that git would not, and does the git fallback after it behave as before"
  - "PATTERN-gitrepo-client-boundary (index line and background) and internal/gitrepo/doc.go: does their claim of same bytes and of falling back wherever git could write otherwise agree with the code, and with the decision record's wording of the widening"
  - "Tests in internal/gitrepo (push_test.go, push_destination_integration_test.go): which of the decline conditions and which byte-equality claims are actually checked, and do any changed or affected tests sit in a tier that needs running"
  - "cmd/lym/gitrepoboundary_test.go: does removing recordPush from the pinned list follow from the change, or does it drop a check on a path that can still run git"
  - "Claims and departures: the decision record ties landing to a before/after git-process measurement with the before figure reused; check what the commit messages and research docs state about the figures and about git-call-census ranks"
---

Seeded from the committed diff `09fd48822..HEAD` and the decision record. The bulk of the risk is the new file `internal/gitrepo/trackingwrites.go`, which replaces git writes with in-process ones under a byte-for-byte condition.
