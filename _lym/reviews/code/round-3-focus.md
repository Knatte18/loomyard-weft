---
round: 3
focus:
  - "PATTERN-fabric-core and store compaction: in internal/fabriccore/housekeeping.go and internal/fabricengine/housekeeping.go#housekeepStores, settle whether the choice between full gc, geometric repack, gc --auto and nothing, and which stamp times (Compacted, Pruned) a successful run writes, are decided in fabriccore with no branching of their own left in the engine; and whether internal/fabriccore/housekeeping_test.go holds tier0 rows for never compacted live and idle, compacted earlier today live, compacted today idle with pruning a day old, compacted and pruned today idle, and a stamp dated in the future."
  - "Report run unit: in internal/reportengine/doc.go's `# The run unit` section, settle whether the text now says a report reads only the records repository's local archive tags and that a local tag older than fabric.archive_tag_retention_days may have been deleted, so a report covers only runs inside that window, matching the PATTERN-pair-remote sentence on `lym report landed`."
---

Both entries cover code changed after round 2's review, which no fresh reviewer has read.
