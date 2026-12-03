---
round: 2
entries:
  - key: redundant-kept-branch-guard-row
    status: closed
    finding: F10
    reason: "e688ff29a deletes the guard row and its doc-comment line from broadguards_test.go, and moves the CodeBranchKeptReason assertion into DiscardsAnUnlandedTaskBranchUnderAnArchiveTag in broadflows_test.go with the doc comment extended"
---
