---
round: 1
entries:
  - key: tier0-rows-hand-written-tmux-answers
    status: closed
    finding: F1
    reason: "04997584e (with 60f77b81e, 985534439) replaces the named hand-written rows with pure-function tables (SessionStrands, planShellWindowMoves, relevantWindow, planSessionNameChecks, followTargetWindow, clientsAtAnotherSize, bindingsStale) and real-tmux steps or tier-2 rows (window target, generation adoption); the fake rows left at those sites inject a failure or an unreal answer"
---
