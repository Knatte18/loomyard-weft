---
round: 2
focus:
  - "internal/fabricengine/bolt.go `readUpstream`: for a board branch with a configured upstream whose remote-tracking ref is gone, does the Bolt pull still return the upstream read's error as at the review base, through `fabriccore.BoltPullVerdict` (internal/fabriccore/boltpull.go), rather than ending with an empty outcome? Compare `Repo.UpstreamSHA` (internal/gitrepo/blobread.go) with `Repo.Upstream` (internal/gitrepo/refreads.go) for that state."
  - "internal/fabricengine/replay.go `parentHoldsTaskWorkAt` and internal/fabricengine/warpforward.go `HeadContains`: the run reader in internal/pairteardown/runread.go calls `HeadContains`, `OriginParentHoldsTaskWork` and `ParentHoldsTaskWork`. Do these exported reads take HEAD and ref reads from a reader built for the call, as the other converted exported reads do?"
  - "internal/fabricengine/broadlocks_test.go `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited`: merge reads the code checkout's status before the records write lock and again under it (internal/fabriccore/mergeflow.go). Would a test fail if the snapshot reader's per-phase status cache (internal/fabricengine/snapshotread.go) were not dropped at the phase change and a tracked change made during the wait read as clean?"
  - "_lym/landing/summary.md: does the description's account of when the classified push reads its side match `pushJob.run` (internal/fabricengine/pushclassified.go, which passes a nil lock) and `stepPush` and `judgePushOrigin` in internal/fabriccore/pushside.go?"
---

Each entry names a site and the question to settle; none pre-states a verdict.
