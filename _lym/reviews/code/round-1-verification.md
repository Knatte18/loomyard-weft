---
round: 1
entries:
  - key: stale-repin-skips-session-status-line-count
    status: closed
    finding: F1
    reason: "6e19ed218 and 79b3add47: repinStaleBindingsLocked calls repinSessionLineCountsLocked, which sets reed sessions at another numeric status to 4 with warn-only errors; test and Merge danger updated"
  - key: tmuxrec-recordings-hand-edited
    status: open
    reason: "records review finding F2 (MEDIUM there), which is not among the findings listed for this verification, so it stays open unchecked"
---
