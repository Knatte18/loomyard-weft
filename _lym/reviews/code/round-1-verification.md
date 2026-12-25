---
round: 1
entries:
  - key: gaming-report-retry-no-backoff
    status: closed
    finding: F1
    reason: "b97753b32: Update-Playing in farmGamingFunctions sets $gaming.told before Test-Running and Send-Playing, so a failed or skipped report waits for the next minutely pass, and the comment says so"
---
