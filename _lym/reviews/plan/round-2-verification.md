---
round: 2
entries:
  - key: reexec-server-never-reaps-children
    status: closed
    finding: F12
    reason: "No fix commit yet (uncommitted weft diff): card 7's serve paragraph calls proc.ReapInheritedChildren before hubview.Run, logs a failure and goes on, and Uses lists internal/proc#ReapInheritedChildren."
  - key: serve-test-real-time-hang
    status: closed
    finding: F13
    reason: "No fix commit yet (uncommitted weft diff): card 7's test uses --idle-bound 10s, sends an authorized request every second until the second serve (--lock-wait 100ms) is refused, waits up to a minute, and serve states a 5-second LockWait."
---
