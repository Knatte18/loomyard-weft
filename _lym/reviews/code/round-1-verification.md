---
round: 1
entries:
  - key: narrow-engine-test-of-bolt-squash-switch
    status: closed
    finding: F1
    reason: "Commit 9b54f4dc7 deletes TestLoadConfig_ReadsTheBoltSquashSwitch; squashBoardFlow in internal/fabricengine/broadsquash_test.go asserts BoltSquash false at its start, and after the expiry checks writes bolt_squash: true and asserts true, with no pull after the write"
---
