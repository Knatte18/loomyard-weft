---
round: 1
entries:
  - key: overview-autonomy-table-missing-nudge-await
    status: closed
    finding: F1
    reason: "d2563ad6c inserts the nudge row in docs/overview.md between the landing re-run row and the cold-piecer row; ./internal/orchengine passes."
  - key: nudge-reply-activity-records-false-settle
    status: closed
    finding: F2
    reason: "d2563ad6c and 1e2c6ff40: carryNudge settles only when the child runs at another row visit, drops silently when it stops running; EndedAt is gone, docs and tests updated."
---
