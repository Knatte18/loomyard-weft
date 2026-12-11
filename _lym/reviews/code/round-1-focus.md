---
round: 1
focus:
  - "internal/driftengine/capture.go holdCaptureMarker and both call sites: settle whether a shared (read) flock taken with a blocking AcquireReadLock is sound against ProbeLock's exclusive TryAcquireWriteLock, including whether a capture can block or stall behind a probe, and whether an error path after the marker is taken (slot refusal, ctx end, InheritedSlot) always releases it."
  - "internal/driftengine/spawn.go Active and the other readers of capture activity (spawn.go StartCapture, baseline.go, wait.go awaitCaptureEnd, driftcli/cli.go readStatus, driftcli/wiring.go verbStatus): settle whether the record's goal (Active reports a queued capture) is fully met, and whether leaving these other CaptureLock-only probes unchanged is in scope or leaves a disagreement with the new doc wording."
  - "internal/driftengine/doc.go, capture.go and paths.go comments: settle whether the rewritten package doc and function docs state the marker/slot/lock ordering correctly for both capture and compare, without contradicting compare.go, and whether they meet the repository's comment conventions."
  - "internal/driftengine/capture_test.go: settle whether the new Active assertions actually exercise the queued-slot path (Active true only because of the marker, not the capture lock), and whether the renamed subtest name and added assertions follow the repository's test-economy and naming rules."
  - "Commit 370684f6f message: settle whether the Root-Cause trailer and body match the record's goal and the diff."
---

The answer key is a goal-only decision record: have the capture hold its own marker while it waits for its slot, as the compare does, and correct the package doc.
The diff is one commit touching capture.go, capture_test.go, doc.go, paths.go and spawn.go.
