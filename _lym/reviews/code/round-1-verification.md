---
round: 1
entries:
  - key: finalize-reuses-inert-carried-entry
    status: closed
    finding: F1
    reason: "519895c0b (comment reflow 344f6de34): only recordPass sets greenEntry.RanOnTree, and subtract passes exactTreeOnly to covered, so a Finalize call skips the entry recordInertCarried writes; the finalize test row now runs parent-align first"
---
