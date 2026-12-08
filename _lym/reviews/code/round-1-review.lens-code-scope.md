```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points.

**Decisions** (the board entry's `## Goal` points; the record has no `Added after Discussion` entries):
- **G0** (operator): local archive tags are kept 30 days, and the tags stay on origin.
- **I1:** delete local `archive/*` tags older than the retention, 30 days by default, dated by the tag's own date. Never delete one on origin, and never one whose push to origin is not confirmed.
- **I2:** compact while other sessions are live with a geometric repack that deletes no object. The pruning step runs only when no other session is live.
- **I3:** run at most once per repository per day, recorded under the hub's `.lym`.
- **I4:** the first run after landing compacts weft and warp, and the change description reports counts and sizes before and after.
- **I5:** a test covers the retention cut, a younger tag that is kept, and a repack that leaves every reachable object readable.

**Changes and the decisions they trace to:**
- **C1** `internal/fabriccore/housekeeping.go` (`CompactionDue`, `ExpiredArchiveTags`, `DroppableArchiveTags`) and the `doc.go` paragraph → I1, I3. The doc paragraph is forced by C1.
- **C2** `internal/fabricengine/housekeeping.go`: `housekeepStores`, `otherPairsLive`, `compactStore`, `dropExpiredArchiveTags`, `runAutoGC` and the stamp → I1, I2, I3. The full `git gc` on an idle daily run is I2's pruning step.
- **C3** `config.go` (`ArchiveTagRetentionKey`, field, `ArchiveTagRetention`, category), the `template.yaml` key and the `configreg_test.go` machine-key list → I1's "30 days by default". The registry test edit is forced by the new key.
- **C4** `internal/lymdirs/dirs.go` `HousekeepingDirName` → I3.
- **C5** `runners.go` call-site signature → forced by C2.
- **C6** `topology.go` `SetInFlightProbe` doc → forced by C2.
- **C7** `internal/fabricengine/doc.go` and `pattern/PATTERN-fabric-boundary.md` → forced by C2 (rule documents it makes stale).
- **C8** `fabriccore/housekeeping_test.go`, plus `broadflows_test.go` and `broadrig_test.go` (WithRemote housekeeping assertions, `tagDatedCommit`, `requireReachableObjectsReadable`) → I5.
- No change lacks a decision.

**Decisions and the changes that build them:**
- G0 → C1, C2, C3 (30-day default; origin is only read with `ls-remote` and never written).
- I1 → C1, C2, C3, **partly**: the date is the named commit's committer time, not the tag's own date (F2).
- I2 → C2.
- I3 → C1, C2, C4.
- I4 → **partly**: the change description has before figures only (F1).
- I5 → C8.

**Findings**

- **F1.** MEDIUM · decision · `_lym/landing/summary.md:45`
  I4 is half built. The board asks for counts and sizes "before and after" in the change description, but the summary gives before figures only and says "The after figures need the first compaction by an installed build that holds this change, so they are not in this description."
  The after figures exist only once the change has landed and its first run has passed, so the branch cannot carry them as I4 is worded. Measuring on a clone of the stores is the one way the fixer could reach them on the branch.
  Fix: leave the code as it is and defer to the run's parent. The parent either accepts a post-landing measurement, filing it as a board note, or asks the fixer to measure a clone of both stores with this build and report it as such.
  Evidence: board entry body ("The first run after landing compacts weft and warp; report the counts and sizes before and after in the change description"); `_lym/landing/summary.md:41-45`.

- **F2.** MEDIUM · decision · `internal/fabricengine/housekeeping.go:175`
  I1 says "read from the tag's own date". `dropExpiredArchiveTags` dates each tag by `ref.Committed`, the named commit's committer time (`gitrepo/historyreads.go:28-29`). `fabriccore.ArchiveTagCopy`'s doc (`internal/fabriccore/housekeeping.go`, diff lines 37-38) says this is because a lightweight tag has no date.
  So a tag made today on a commit older than the retention counts as expired at once and can lose its local copy well inside 30 days. Its origin copy is kept.
  This departs from the entry's wording, and no `Pattern-Departure:` trailer or added entry records it.
  Fix: defer to the parent to rule. One option keeps commit dating and records it. The other dates a tag by when it was made, for example an annotated archive tag, or a creation time lym records itself.
  Evidence: board entry I1; `housekeeping.go:173-176`; `gitrepo/historyreads.go:22-29`.

Tool calls: none. Throwaway repositories created: none.
