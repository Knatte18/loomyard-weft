---
round: 1
entries:
  - key: opened-session-owner-dir-missing-swept
    status: closed
    finding: F1
    reason: "Commit 46cb4a36d makes Runner.Open os.MkdirAll(sessionDir) before launchWithTenter and makes lymtemp.SessionDir Lstat the owner and refuse a missing one (tested and documented); befc3b9eb removes the directory when the tenter start fails."
---
