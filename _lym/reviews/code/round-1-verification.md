---
round: 1
entries:
  - key: state-dir-walk-finds-account-dir
    status: closed
    finding: F1
    reason: "0424acb46: Check passes Values[PlaceholderAccountDir] to the probe, whose find prunes its resolved path beneath guarded directories, and the hub test and its doc comment now want only ownPath written (read, not re-run)"
---
