---
round: 1
ledger:
  - key: verdict-moved-status-named-as-step-in-flight
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
---

Round 1: `deadLoopStop` (`internal/shedverbs/loopwait.go`) decides that the status file moved from the producer alone.
A step child moves it both by skipping gated rows and by committing its row's verdict, and only the first leaves the named row in flight.
The doc comment states the same claim, and no test row separates the two cases.
The bounce back to the starting producer is the same root and is folded into this key.
The fix is marked `design-wrong` because it changes the rule that decides which step is in flight and adds a new message wording.
