---
round: 2
focus:
  - "internal/gitrepo/gogit.go (readGoGit, syncPacks, dropHeld, armIdleRelease, checkoutStorage): after a release or an idle drop, can any read, such as a ref or config poll (fabricengine.HeadContains, codeTipAt), decode the pack index and arm no release? If index building is tied to object lookups, does every go-git path reaching the index from inside a readGoGit closure go through it, and is a failed sync still reported to the caller?"
  - "TestObjectStore_ReleaseReturnsPackIndexMemory in internal/gitrepo/gogit_test.go: does each case start with no index live, does a ref read after the idle drop get measured, does the read build what the quoted bytes-per-object and decode-time figures claim, and does the test fail without the behaviour it holds?"
  - "The long-lived kinds' waits: internal/gatecli/detachfront.go front.run, internal/runpusher/run.go before each deps.Wait, and the dobby's Sleep wired in internal/beamcli/dobbydeps.go: what does each drop before waiting, which test fails if that is removed, and does internal/dobbyengine keep its import list?"
  - "internal/logger/retention.go (planSweep, TraceFilesFor) and cmd/lym/heapsignal_unix.go: is every heap report written on SIGUSR1 removed with its trace, never listed as a trace, and covered by a test?"
  - "_lym/landing/summary.md, docs/research/wait-process-live-after-figures.md and its docs/research/README.md entry: does each figure, attribution and outcome match what was measured and what the diff does?"
---
