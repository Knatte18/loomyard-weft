```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found:**
- **Local `archive/` tag deletion** (`fabricengine/housekeeping.go` `dropExpiredArchiveTags`):
  - `pattern/PATTERN-pair-remote.md` "Archive tags are kept" and the PATTERN.md summary of `PATTERN-pair-remote`, which says archive tags stay. Not covered.
  - Local-tag readers `reportengine/source.go:78` `Open` and `gatecli/report.go:128` `readSlugFixers`, plus the `reportengine/doc.go` run model at lines 25 and 32. Not covered.
  - `SlugRecordsTags` reads origin too. Covered.
  - `fabricengine/doc.go` and `PATTERN-fabric-boundary.md` Store housekeeping. Covered.
- **Compaction in place of `gc --auto`** (`housekeepStores`):
  - `fabricengine/remove.go:77`, `Remove`'s doc comment. Not covered.
  - `topology.go` `SetInFlightProbe`, `PATTERN-fabric-boundary.md` and the file header. Covered.
  - The `docs/research/speed/*` mentions are measurement reports and exempt.
- **`housekeepStores` signature**: its one caller, `runners.go:662`, is covered.
- **New key `fabric.archive_tag_retention_days`**: `config.go` Categories, `template.yaml`, `configreg_test.go` `wantMachineKeys` and the `ConfigSpec` doc are covered. No user doc lists fabric keys; a search for `push_notice_after_min` found none outside code.
- **`lymdirs.HousekeepingDirName`**: one user, `compactionStampPath`. Covered. No test enumerates the lymdirs names.
- **`fabriccore` doc**: covered.
- **Commit trailers**: none. No `Pattern-Departure:` names `PATTERN-pair-remote`.

**Findings:**

1. **BLOCKING, design.** `internal/fabricengine/housekeeping.go:189` deletes local `archive/` tags. That violates the listed constraint `PATTERN-pair-remote` ("archive tags stay"), whose rule reads "No code deletes an `archive/&lt;slug&gt;/*` tag, locally or on origin" (`pattern/PATTERN-pair-remote.md:170`). The diff neither amends that rule nor its PATTERN.md summary, and no `Pattern-Departure:` trailer names it. Only `PATTERN-fabric-boundary.md` was updated. Evidence: `pattern/PATTERN-pair-remote.md:168-175` and the PATTERN.md `PATTERN-pair-remote` line in the constraints list.

2. **MEDIUM, design.** `internal/reportengine/source.go:78` and `internal/gatecli/report.go:128` build every run report (runs, cost, timing, landed, fixers, raddle) from local archive tags only. Once housekeeping deletes tags past retention, and the full gc prunes their objects, runs older than 30 days drop silently out of those reports. `PATTERN-pair-remote.md:172` itself says "`lym report landed` reads them". The diff neither adapts the readers nor documents the loss. Evidence: `reportengine/source.go:78`, `gatecli/report.go:128`, `reportengine/doc.go:25,32`.

3. **LOW, consistency.** `internal/fabricengine/remove.go:77`: `Remove`'s doc comment still says it "runs a best-effort `git gc --auto` in each" store. It now runs the daily compaction (tag expiry, then a full gc or a geometric repack), with `gc --auto` only between daily runs. Evidence: `remove.go:77` against `housekeeping.go:87-118`.

I created no throwaway repositories.

Tool calls:
1. Grep for docs, rules and tests naming `gc --auto`, `housekeepStores` and the fabric keys: my context had no repository-wide search for them.
2. Grep for `remove.go` gc mentions, the boundary-test pins and the report readers: needed to find stale doc comments outside the diff.
3. Read the `Remove` doc comment and grep the archive-tag rules in `reportengine/doc.go` and `PATTERN-pair-remote.md`: my context lacked `remove.go:66-80` and the pair-remote background.
4. Read the "Archive tags are kept" rule text and grep for a test enforcing it: needed the exact rule wording to judge the violation.
