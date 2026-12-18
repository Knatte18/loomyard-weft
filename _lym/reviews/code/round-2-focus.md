---
round: 2
focus:
  - "internal/battencli/dobbyreads.go childDriving decides that a running child under a held Go driver lock skips its probe pass. Every Run-Shed Call opens with refreshWatched (internal/battenshed/innerrun.go), which through markBattenWatched (internal/battencli/wire.go) writes or removes the batten-watched marker according to runParentRecorded (internal/battencli/notices.go). The Go driver reads that marker at every stop (internal/sheddriver/drive.go). Settle whether a skipped pass can leave the marker out of step with whether the run's orch strand is recorded, and whether the code resyncs it some other way."
  - "internal/battencli/dobbyreads.go dobbyRunViews sets view.ChildDriving by calling childDriving, which reads the parent lock directory through runLockRecord and parentlock.Store.List. Settle whether an error from that read now fails the whole listing for every run, which it did not do before this diff, and how batten's lockStep treats the same unreadable record."
  - "internal/battenshed/innerrun.go runningStep carries the wait reason for a running inner shed run. Settle whether its wording matches the conditions under which the dobby still gives that run probe passes (internal/battencli/dobbyreads.go, internal/dobbyengine/doc.go)."
---

Round 2 re-checks the code areas where round 1's findings landed. It adds no cap and no verdict.
