---
round: 1
entries:
  - key: batch-lands-unaccepted-fixer-change
    status: closed
    finding: F1
    reason: "8d8cacf36: holdsFixerChange (finalize_queue.go) reads the attempt record; step 1d of landUnderLock leads no batch and judgeMember leaves the member out on a baseline, a decode reason or an error, with leader and member rows"
  - key: queue-tests-stand-in-module-seams
    status: closed
    finding: F2
    reason: "8d8cacf36: Mode is set through setPullRequestMode (configengine.Set), the Mode and ParentOwner wrappers pass each call to the production seam over real state, and the land-blocker row builds a pawl run with a child pair; the Origin closure F2 does not name predates the commit at those sites"
---
