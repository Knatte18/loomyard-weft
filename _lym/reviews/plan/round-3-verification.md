---
round: 3
entries:
  - key: runner-grace-rows-assert-real-time-bound
    status: closed
    finding: F32
    reason: "Uncommitted fix in _lym: card 7 gives the dialer.serve, true and freeMB rows the asked timeouts, graces and commands, and adds the overdueAfter seam that the sleep 600 timeout-flag row sets to never fire."
  - key: tree-upload-leaves-drain-unbounded
    status: closed
    finding: F33
    reason: "Uncommitted fix in _lym: card 9 treats an unfinished upload as not started, refuses its client, ends its read so start sends FrameRunCancel (card 8), rewrites the bound and widens the TestSocket drain row."
  - key: drain-loop-never-backs-off
    status: closed
    finding: F34
    reason: "Uncommitted fix in _lym: card 9's drainWhen backs off from one to eight seconds, wakes on fswatch events and says so in the pattern bullet; card 12's drain wait has the same backoff."
---
