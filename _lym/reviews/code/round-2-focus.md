---
round: 2
focus:
  - "In internal/websterengine, read the keep of changed friction notes (findingtext.go splitRecordsSidePaths and its friction-note predicate, runlevel.go pendingPathsWayForward): what does each caller do for a note that is present, deleted since the recorded base, without a recorded base, or unreadable?"
  - "Compare what AcceptPendingAudit's refusal (auditledger.go) and the pending way forward tell Master for a set holding both a changed friction note and another changed records-side path: do they agree, and does each name only what can be done?"
  - "In TestAcceptPendingAudit_RecordsSidePath (internal/websterengine/suspect_test.go) and TestWebsterGeometry (internal/hubgeom/webstergeom_test.go): which friction behaviours and which Geometry.FrictionDir wiring would still pass if broken?"
  - "Read git log c6f99cd15fee94e238b7752743900825109dde6a..HEAD: does a Root-Cause trailer name the defect this bug fix removes, and do the commit messages and _lym/landing/summary.md match the diff?"
---
