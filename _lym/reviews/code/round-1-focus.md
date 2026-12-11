---
round: 1
focus:
  - "internal/runpusher/run.go recordAttempt and its callers: for each target kind (board, records, landing, parent) and each path where attemptPush returns nil, does the push carry every commit made before attemptedAt on every branch the entry covers, including held or partial pushes, as the new FirstOwed value and its comments assume?"
  - "internal/dobbyengine/pushsummary.go (owedSince, owedLine, the push period) and internal/runpusher/run.go nextDue: what does each other reader of FirstOwed now report or schedule once a landed push moves it, including an entry that holds landings older than the new value, and does that agree with pushledger.SyncStatus and the goal?"
  - "Push paths outside recordAttempt that carry a target's commits (boardengine.SettleOwedPush, other direct pushes of board or records branches, a push followed by a stop, pause or hand-over): does the goal ask them to move or clear first_owed too, and does the field stay correct when they do not?"
  - "Descriptions of the removed hub-wide clear time and of what the sync field counts, across Go comments and docs, including files the diff does not touch such as internal/lymdirs/dirs.go: do they all match the new behaviour?"
  - "internal/pushledger/ledger_test.go, syncstatus_test.go and internal/runpusher/run_test.go: did removing TestUpdate_KeepsTheClearTime and rewriting the SyncStatus rows drop a check of behaviour that still exists, and does the new run test fail without the fix?"
---

The decision record holds only the Goal section, so the Goal (the Seen and Idea text) is the answer key.
The Idea also asks to check first whether the round-window pusher settles its entry after a push that succeeded while new commits came in.
