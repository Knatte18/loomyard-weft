---
round: 2
entries:
  - key: compaction-rules-in-engine
    status: closed
    finding: F11
    reason: "128da9b93 adds fabriccore.StoreCompaction with StoreCompactionFor and RecordedTimes, housekeepStores now switches on that kind and writes the times the core names with no pruneDue or othersLive branching, CompactionDue is unexported, and TestStoreCompactionFor is a tier0 table with every row the finding lists"
---
