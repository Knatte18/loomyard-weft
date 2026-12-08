---
round: 2
focus:
  - "pattern/PATTERN-pair-remote.md and its PATTERN.md line, against the local archive-tag deletion in internal/fabricengine/housekeeping.go: does the rule text match what the code deletes, locally and on origin?"
  - "internal/fabricengine/housekeeping.go, housekeepStores and the compaction stamp: on a hub that is usually live, does the pruning full gc still run, and what do the stamp's times record after a failed, geometric or full run? Do the file header and pattern/PATTERN-fabric-boundary.md describe that behaviour?"
  - "internal/fabricengine/broadflows_test.go, TestRemove_ArchivesTheRecordsTipAndTearsThePairDown: does a case reach the idle-hub full gc and assert the expired tag is gone and both stores stay readable?"
  - "internal/fabricengine/config.go ArchiveTagRetention and the origin tag read in dropExpiredArchiveTags (remoteTagsUnder): what happens with a very large retention value, and with an origin that hangs or fails?"
---
