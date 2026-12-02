---
round: 1
entries:
  - key: duplicate-bug-label-constant
    status: closed
    finding: F2
    reason: "Commit 3484a9b59 removed the bugLabel constant from internal/beamcli/dobbyintake.go; bugNotes now uses gateslot.BugLabel at the slices.Contains filter (line 109) and the DeleteFunc (line 128), the gateslot import is added (line 15), and no bugLabel remains in any Go file."
---
