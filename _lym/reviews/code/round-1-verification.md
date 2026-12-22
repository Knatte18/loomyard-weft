---
round: 1
entries:
  - key: relaunch-under-account-no-caller
    status: closed
    finding: F1
    reason: "f01ebea6b deletes Runner.RelaunchUnderAccount, its doc.go paragraph and its audit comment bullet and map row, keeps relaunchUnderAccount, and adds no allowlist entry."
  - key: confinement-startlimit-no-caller
    status: closed
    finding: F2
    reason: "55b1ab8dc deletes Confinement.StartLimit and its doc comment, keeps timeLimit, which the check starts still call, and adds no allowlist entry."
---
