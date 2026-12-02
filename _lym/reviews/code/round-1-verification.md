---
round: 1
entries:
  - key: beam-land-no-agent-session-refusal
    status: closed
    finding: F1
    reason: "commit 9c57e0b17: land in internal/beamcli/land.go refuses a strand that is neither empty nor an orch before any read, landCmd passes the strand env, TestLand has non-orch refused and orch admitted rows, and PATTERN-landing.md names lym beam land in the review-ending rule"
---
