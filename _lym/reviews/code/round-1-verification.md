---
round: 1
entries:
  - key: verify-parser-positional-on-interleaved-gate-log
    status: closed
    finding: F1
    reason: "fb0f5a81e, 7d6876267: ParseVerifyRun takes identities and Tail from gateslot.ReportedFailures (full subtest path), keeps the positional read for logs with no or incomplete report, and a gate-shaped interleaved row pins pkg/a.TestA/sub"
---
