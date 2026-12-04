---
round: 2
entries:
  - key: finalize-go-over-file-length-ratchet
    status: closed
    finding: F8
    reason: "7e2306043 moves needsGitHubOnDisk to finalize_pr.go and drops the unused import; finalize.go is 1722 lines, matching its ratchet entry and the summary.md figure; TestFileLength passes"
---
