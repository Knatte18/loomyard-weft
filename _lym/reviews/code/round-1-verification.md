---
round: 1
entries:
  - key: testmain-prefix-missing-space-gateslot-mismatch
    status: closed
    finding: F1
    reason: "Commit 64802ebb3 restored the space: every testmain: format string in gitentry.go (165-200) and pushers.go (34, 44) now opens with 'testmain: ', matching gateslot/runlog.go:487-496, and gitentry_test.go:85 pins the full 'testmain: machine finding, this package is not failed for it:' prefix."
---
