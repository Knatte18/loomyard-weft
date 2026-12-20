---
round: 2
entries:
  - key: lock-free-pre-verify-halts-on-no-failing-run
    status: closed
    finding: F12
    reason: "96c7a3dad: gateStop drops a lock-free pre-verify with no failed run (clearFailure, log path), gateAndFix returns before the fixer, preVerify keeps no pass; it splits on preVerifying instead of lockHeld, a locked gate still halts, and a test row covers it"
---
