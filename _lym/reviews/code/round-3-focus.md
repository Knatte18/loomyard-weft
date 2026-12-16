---
round: 3
focus:
  - "internal/beamcli/dobbydeps.go tearDownLeftover and internal/pairteardown (claim.go settleClaim, followup.go removeCancelledRunRecord): after a halted review's pair is removed locally, does its batten run record (running at Run-Shed) get settled, or does it leave the dobby planning passes that internal/battencli/resumereconcile.go resumeRefusal refuses? Check that any new settling route, and the integration test in internal/beamcli/dobbyleftover_integration_test.go, seed and assert that record."
  - "pattern/PATTERN-pair-remote.md, the bullet opening `After a successful removal the composite settles the pair's board entry:`: does it agree with settleClaim in internal/pairteardown/claim.go, which marks a request marked landed done before it reads batten's state, for a halted review whose batten run reads running?"
---

Round 3 targets the open halted-review batten record finding and the pattern settle sentence.
