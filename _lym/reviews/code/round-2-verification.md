---
round: 2
entries:
  - key: missing-package-falls-back-instead-of-refusal
    status: closed
    finding: F1
    reason: "33823bd01 adds farmlisten.ErrPackagesLacking wrapped by packageArchive, and runFarmAttempt (farmattempt.go:344) returns a refusal naming the package, restore and --host local, kept fallback for other errors; the subtest asserts it and no new record."
---
