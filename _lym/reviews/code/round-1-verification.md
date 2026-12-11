---
round: 1
entries:
  - key: reopen-window-setting-read-fails-teardown-resume
    status: closed
    finding: F1
    reason: "c99e29fc2 moves the windowClosed block in reopenWindow below the client check, so a gone task worktree warns and returns nil before any setting read; doc comment and test row added (0 reconciles, as ownerPreflight takes none there)."
---
