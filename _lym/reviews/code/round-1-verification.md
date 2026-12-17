---
round: 1
entries:
  - key: cs-verify-gate-finished-red-not-stalled
    status: closed
    finding: F1
    reason: "bd1bc49e5 rewrites the cs step 3 row, the heading and the gate account (red dotnet build, hibernation, about 17 minutes awake), both findings and _lym/landing/summary.md; the times match the two gate run records and the kernel log."
  - key: git-policy-hold-duration-and-timestamps
    status: closed
    finding: F2
    reason: "bd1bc49e5 states both holds as under two hours, gives the copies as 18:36 and 19:22 UTC by the loomyard orch with both lifts at 20:18, drops the 19:10:39 time and corrects _lym/landing/summary.md."
---
