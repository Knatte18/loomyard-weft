```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F11 and F12 changes agree with the docs and references around them.

**LOW** — `_lym/landing/summary.md:28-29`: the change description is stale.
It says the rules in `internal/fabriccore/housekeeping.go` are "`CompactionDue`, `ExpiredArchiveTags` and `DroppableArchiveTags`".
F11 removed the exported `CompactionDue` (it is now the unexported `compactionDue`) and added `StoreCompactionFor`, `StoreCompaction` and `RecordedTimes`, and the description does not mention them.

**LOW** — `internal/fabriccore/doc.go:68-69`: the package doc is stale.
It still says the daily-compaction rules "say when a store is due one, and which local archive tags are past retention and held on origin".
After F11 the core also decides which kind of compaction a store gets (full gc, geometric repack, `gc --auto` or nothing) and which times a success records.
The new file header of `fabriccore/housekeeping.go` says this, but its twin in `doc.go` was not updated.

Checked and consistent:
- `PATTERN-fabric-boundary.md:134-146` describes the behaviour, which F11 did not change.
- The `housekeepStores` doc comment and the engine file header still match the behaviour.
- No other code calls `CompactionDue`.
- The F12 sentence uses the key name `fabric.archive_tag_retention_days`, which matches the PATTERN files.

Throwaway repositories created: none.

Tool calls:
1. Grepped for references to the moved symbols and read `fabriccore/doc.go` and `PATTERN-fabric-core` mentions, which my context did not hold.
2. Read `fabriccore/doc.go:60-75`, `PATTERN-fabric-boundary.md:130-150` and the compaction lines of `summary.md`, which my context did not show.
3. Read `summary.md:26-32` to quote the stale line exactly.
