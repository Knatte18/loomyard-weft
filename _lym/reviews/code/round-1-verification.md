---
round: 1
entries:
  - key: record-names-and-round-filenames-retyped
    status: closed
    finding: F1
    reason: "e532adbd7: records.go takes every record name from recordName (slash path under _lym of the owner's path), written or not, and matches rounds with shedadapters.ParseRoundReviewName; the regex and name literals are gone"
---
