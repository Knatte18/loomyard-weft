---
round: 2
entries:
  - key: class-parametrized-no-tier0-reader-test
    status: closed
    finding: F2
    reason: "5356f5d66 adds the ClassParametrized row to TestReadJUnitResults in junit_test.go over the unedited class-parametrized.xml; nonEmptyLines (trx.go:169) trims each line's ends and keeps inner spacing, failureKeptLines is 80, so the seven wanted lines and zero dropped match the recording by reading, not by a run."
---
