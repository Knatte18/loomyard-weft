---
round: 1
ledger:
  - key: prreview-tented-halt-before-status-read
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding.
`closeRecordedPullRequest` in `internal/landingshed/prreview.go` halts in a tent before it reads the pull request's status, so a merged or closed pull request halts the run although nothing would be written on GitHub.
The review's finding text gives the correction and a test row to add.
It notes one point as unverified: the name of the merged-status scripted answer in the test file.
