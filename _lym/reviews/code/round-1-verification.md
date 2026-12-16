---
round: 1
entries:
  - key: at-work-chased-overrun-rechased-and-posted
    status: closed
    finding: F1
    reason: "Commit 8f3664ad8: readRunningStalls (runstall.go, case d.atWorkRuns[slug]) appends stallKindOverrun to unread when it keeps a chased stall, and knockoff.go skips unread kinds before chaseStall, so the stall is neither chased nor posted while the run is at work; the doc and branch comments say so and the AfterWorkUnderWay rows assert the counts."
  - key: chased-stall-silent-after-pause-lift
    status: closed
    finding: F2
    reason: "Commit 8f3664ad8: liftStall (knockoff.go) clears HeldAt and sets LiftedAt for every held stall, chased or not, and lastChase returns the latest of ChasedAt, LastChasedAt and LiftedAt, so the next chase and the post come one interval after the lift; the hold-after-chase and verify-cover rows were changed to match."
---
