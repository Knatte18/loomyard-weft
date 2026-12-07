---
round: 1
entries:
  - key: chased-overrun-stall-dropped-while-at-work
    status: closed
    finding: F1
    reason: "6d2f3ace6 keeps the chased overrun stall of the current row in the atWorkRuns case of readRunningStalls and drops an unchased one, documents it there and in doc.go, and adds AChasedStallIsNotChasedAgain/AfterWorkUnderWay; leaving the kind out of unread is harmless, as chaseStall sends nothing more for a chased slow stall"
---
