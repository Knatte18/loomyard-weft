---
round: 1
entries:
  - key: leaser-test-rewrites-farmlisten-state-record
    status: closed
    finding: F1
    reason: "8e70fae54 adds listenerLeaser.now, which Farm reads, sets it at all construction sites, and replaces the new test's state rewrite with a readAfter clock column."
---
