---
round: 1
ledger:
  - key: tentpeer-recvmsg-not-cloexec
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1: F1 (NIT, design) says the descriptor `dialFromTent` receives is not close-on-exec. The fix is one flag argument, `unix.MSG_CMSG_CLOEXEC`, so it is mechanical. No other finding stands.
