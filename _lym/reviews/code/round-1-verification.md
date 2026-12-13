---
round: 1
entries:
  - key: foreign-record-done-fact-only-in-lym-cache
    status: closed
    finding: F1
    reason: "7f1894a15 (with ead8b1fe9) stores each entry's handle and state in board.json foreign_waits (store.go, foreign.go RefreshForeignWaits inside boardCriticalSection, replayforeign.go); .lym keeps only unread marks and the owed render, and PATTERN-lym-files says so."
---
