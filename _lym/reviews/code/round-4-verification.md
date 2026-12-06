---
round: 4
entries:
  - key: credentials-file-stand-in-written-by-hand
    status: closed
    finding: F1
    reason: "3a4d6ac14 and 1d7d99abf make TestUsageEndpoint_Contract read each registered credentials file and fail on a bad accessToken or expiresAt, skipping only when no file was read, and loginWithToken's doc names the check; an absent expiresAt is accepted as the reader does."
  - key: summary-describes-deleted-both-windows-recording
    status: closed
    finding: F2
    reason: "_lym/landing/summary.md's Recordings bullet now says no recording holds a started five-hour window and that source.yaml beside it gives its source, with no both-windows.json mention left."
---
