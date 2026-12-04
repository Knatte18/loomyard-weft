---
round: 2
entries:
  - key: gatecli-doc-past-ratchet-entry
    status: closed
    finding: F11
    reason: "Commit 6ba5956ec merged four doc.go comment lines into one; doc.go is 1035 lines, equal to its unchanged ratchet entry of 1035 in cmd/lym/filelength_test.go."
  - key: gateslot-runlog-past-ratchet-entry
    status: closed
    finding: F12
    reason: "Commit 22661972d joined two Placement comment lines in runlog.go; it is 1038 lines, equal to its ratchet entry of 1038 in cmd/lym/filelength_test.go."
---
