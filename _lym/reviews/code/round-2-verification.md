---
round: 2
entries:
  - key: hand-written-proc-fixtures-no-recording
    status: open
    reason: "Records review finding F20, which is not among the findings reported fixed; no listed finding maps to it."
  - key: hubdirectory-test-mixes-tiers
    status: closed
    finding: F22
    reason: "Commit 47a8979eb moves TestHubDirectoryRecordsRepository into cli_test.go, a tier1 file with tiergate.Require(t, 1) and the gitkit import; hubdirectory_test.go now holds only the tier0 TestHubDirectory and no gitkit import."
---
