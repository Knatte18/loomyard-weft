---
round: 1
entries:
  - key: unreadable-snapshot-errors-no-way-forward
    status: closed
    finding: F1
    reason: "f218e0f86 and 92bf893b5: all three errors in internal/loomshed/aheadscope.go end in a way forward clause (goto Ahead-Check and resume; the record error restores from git first, not by hand edit, per refusal-spec), each reached by a row of TestValidatePlan_AheadSnapshotRead."
---
