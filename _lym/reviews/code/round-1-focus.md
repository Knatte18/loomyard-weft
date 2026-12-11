---
round: 1
focus:
  - "internal/gaterun/prebuild.go, holdStored against pruneUnheld: walk the interleavings of two or more processes over one hold file (a reader waiting on a file the prune then unlinks, a third process recreating the path before the reader's Chtimes, the prune removing the binary but failing on the hold file) and settle whether a run can return held=true while holding nothing on the live path."
  - "internal/gaterun/prebuild.go, pruneStore over every kind of store entry (binaries, source index entries, hold files, anything else the store writes): settle what lock.TrackedFileLockPath yields for each, whether the prune can leave or create stray files, and whether removing a lock file while holding it works on every platform the repository supports."
  - "The prebuilt-lost line in internal/gatecli/tierrun.go (runInvocations) and internal/gaterun/attempt.go (RunAttempt): settle whether a call with one run that lost its binary beside another run's real test failure, or a retried run that later passes, is still read as unjudged by verifytree, the landing gate and endedUnjudged in detachfixer.go, and how that compares with the runner-crash and memory-pressure lines."
  - "Whether the line reaches the log each reader reads, local, farm and detached runs alike, and covers every way a gate run can use a prebuilt lym; compare with each place the repository handles RunnerCrash, MemoryPressure, ConfigRefused or their halt kinds and finders, including docs and stencils that enumerate them."
  - "internal/landingshed FixerHead (fixerrun.go judge, finalize.go endSpent and rebaseAfterParentMerge): settle for every way a fixer turn or session can end, including without reaching the turn check or after a resume, and for an attempt record written before this change, whether the halt names exactly the fixer's own commits; also check other rows and other writers of the attempt record that share this code."
  - "Comments, package docs and commit messages that state why a binary can vanish or what the hold guarantees (HaltKind.Transient, UnjudgedAdvice, gaterun/doc.go, prebuiltRetention): settle whether they agree with each other and with the code after the hold was added."
  - "Tests against the two goals in the decision record: settle whether the new prebuild and landing tests would fail if the hold were not taken by prebuildLym on both its reuse and fresh-build paths, or if the lost line were not emitted by either runner."
---

Seeded from the decision record and the committed diff `54b780b015f8aaa3a46b49ffd997a6d1b3cb2495..HEAD`.
The entries are open questions, not findings, and do not limit the review to these places.
