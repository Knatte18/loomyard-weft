---
round: 2
entries:
  - key: intake-filter-test-handwrites-hubissues-reads
    status: closed
    finding: F1
    reason: "Commit a3735cd25 (choice B) removed the hand-written hubissues.IssueRead block and the unrecordedIssues assertion from dobbyintake_integration_test.go, dobbyintake.go matches its merge-base text, and the List row of mail-board.md no longer claims the filter is driven; go vet ./internal/beamcli is clean."
---
