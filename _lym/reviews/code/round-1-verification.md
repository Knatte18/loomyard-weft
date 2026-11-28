---
round: 1
entries:
  - key: recordwrite-engine-name-declared-twice
    status: closed
    finding: F1
    reason: "e568677b8 declares shedrecipe.LoomRecordWriteEngine once, uses it in the registry key, LoomRecordEngines, entries_recordwrite.go and decision.go, and drops the local constant."
  - key: stored-record-probe-failures-lack-way-forward
    status: closed
    finding: F2
    reason: "d96075d26 ends the stat, board-open and record-read errors of refuseMissingStoredRecord in a way forward; the new UnreadableBoardRefusesNamingTheWayForward subtest passes."
---
