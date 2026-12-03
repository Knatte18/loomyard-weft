---
round: 2
focus:
  - "internal/shuttleengine/claudeengine/launchroom.go `ReserveLaunchRoom`: does a launch whose spec ConfigRole is the operator agent role wait for account room in a task worktree on auto, and does the doc comment list every launch admitted at once?"
  - "internal/shuttleengine/run.go `start`: does every fresh attempt, including the fresh fallback after an interrupted resume and each retry, ask for account room with that attempt's own spec before `r.launch`, while a resume attempt stays unheld?"
  - "internal/shuttleengine/run.go `start`: after `waitForAccountRoom` returns, is a pause that began during the wait honoured before the launch, and is room asked again when the pause held the start?"
  - "docs/reference/claude-accounts.md: do the account-block bullet and the ledger sentence name the launch waits the code now shows and keeps?"
---

Round 2 re-checks the sites the round-1 gating findings touched.
