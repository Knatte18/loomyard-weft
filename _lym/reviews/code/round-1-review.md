---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: pattern/PATTERN-pair-remote.md#Archive tags are kept
    summary: "The diff deletes local archive/ tags in housekeeping.go, which breaks the listed constraint PATTERN-pair-remote (\"archive tags stay\"; \"No code deletes an archive/<slug>/* tag, locally or on origin\"). The diff amends neither the rule nor its PATTERN.md summary, and no Pattern-Departure trailer names it."
    fix: "Amend the constraint in the same diff so it allows exactly what the board entry asks for. In pattern/PATTERN-pair-remote.md, under `## Archive tags are kept`, change the Rule line to: no code deletes an `archive/<slug>/*` tag on origin, and only `internal/fabricengine/housekeeping.go` deletes a local one, when it is past `fabric.archive_tag_retention_days` and origin holds it at the same commit. Keep the sentence that `CleanupRemoteWarp` pushes the tags origin lacks and deletes none. Rewrite the sentence about `lym report landed` to match how F2 is settled. In PATTERN.md, change the `PATTERN-pair-remote` line's closing clause `archive tags stay` to `archive tags stay on origin; locally only fabric housekeeping drops one past retention that origin holds`. Unverified: whether a test bounds the length or wording of the PATTERN.md line; run the gate on the package that holds the PATTERN index test after the edit."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/reportengine/source.go:78
    summary: "Every run report (`lym report` runs, cost, timing, landed, fixers, raddle) is built from local archive tags only (reportengine.Open, gatecli readSlugFixers). Once housekeeping drops a tag past retention and the idle-hub gc prunes its objects, that run silently leaves every report. The diff neither adapts the readers nor says so."
    fix: "Leave the code in place and defer this to the run's parent, who picks one of two: (a) accept that reports cover only the local retention window, and add a sentence saying so to internal/reportengine/doc.go's run-unit section and to the F1 rule text; or (b) build report reads of origin's archive tags, fetched on demand, as a separate task filed as a board note."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/fabricengine/housekeeping.go:175
    summary: "The board entry asks for each tag's age to be read from the tag's own date. dropExpiredArchiveTags instead dates a tag by the committer time of the commit it names (TagRef.Committed). A tag made today on a commit older than 30 days, such as a records tip with no new commit at teardown or a discarded task branch with an old tip, loses its local copy at the next daily compaction, well inside the operator's 30-day keep. No record entry or trailer accepts the substitution."
    fix: "Leave the code in place and defer to the run's parent, who rules one of two: (a) accept dating by the named commit and record that ruling; or (b) date a tag by when it was made, for example by making archive tags annotated (gitrepo.CreateTag, with TagRefs and remoteTagsUnder already peeling) or by keeping a creation record beside the compaction stamp. Then ExpiredArchiveTags gets that date in ArchiveTagCopy.Dated."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:45
    summary: "The board entry asks the change description to give the stores' counts and sizes before and after the first compaction. The summary gives only the before figures and says the after figures need an installed build, so that goal point is unmet on the branch."
    fix: "Leave the code and description as they are and defer to the run's parent, who either accepts a measurement after landing (the first daily compaction by the installed build, filed as a board note to record the after figures) or has the operator run the compaction on the live stores before landing. Running it on the live stores deletes local tags, so it is the operator's call, not the fixer's."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/housekeeping.go#housekeepStores
    summary: "One stamp counts both kinds of daily compaction as done. On a hub that is nearly always live, the day's first removal runs the geometric repack and stamps the store. Every later idle removal that day runs only `gc --auto`, which the summary itself says rarely fires after a geometric repack. So the pruning gc runs only on a day whose first due removal finds the hub idle, and the objects of dropped tags are freed only by chance."
    fix: "Give compactionStamp a second time field, `Pruned time.Time` with json key `pruned`, written only when the full gc succeeds. In housekeepStores, when !othersLive and fabriccore.CompactionDue(stamp.Pruned, found, now), run compactStore's full gc path and write both times. Otherwise, when CompactionDue(stamp.Compacted, found, now), run it as now: geometric when othersLive, and on success write Compacted and keep Pruned. Otherwise run runAutoGC when !othersLive. Update the housekeeping.go file header and the PATTERN-fabric-boundary.md Store housekeeping bullets to say that the pruning gc runs on the first idle removal once a day."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/broadflows_test.go#TestRemove_ArchivesTheRecordsTipAndTearsThePairDown
    summary: "No test asserts anything after the idle-hub full gc, the one compaction step that deletes objects and tags. The broad test sets only the live probe, so it drives the geometric path alone."
    fix: "In one subtest of TestRemove_ArchivesTheRecordsTipAndTearsThePairDown whose Remove runs with no in-flight probe, add an expired tag that origin holds, made with tagDatedCommit and pushed. After Remove, assert that the tag is gone locally and that requireReachableObjectsReadable passes on mustRecordsRepoRoot(t, l) and l.WorktreePath(). Unverified: which subtests run Remove with a nil probe; the tests lens names broadflows_test.go:314 and :335. Also unverified: that the new assertion fails once the gc path is broken."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:60
    summary: "The blast radius 'fabric' names less than the diff can break. Dropping local archive tags also changes what every `lym report` command reads (F2), outside fabric."
    fix: "Change the `**Blast radius:**` line to `**Blast radius:** hub`."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/remove.go:77
    summary: "Remove's doc comment still says it runs a best-effort `git gc --auto` in each store after a successful teardown, but it now runs the daily compaction (tag expiry, then a full gc or a geometric repack) and `gc --auto` only between daily runs."
    fix: "Replace the comment line with two lines. First: // After a successful teardown, Remove disables auto gc in both hub stores and compacts each, best-effort. Second: // Once a day it drops expired local archive tags origin holds and repacks; otherwise it runs `git gc --auto` while no other pair is live."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/config.go#ArchiveTagRetention
    summary: "A very large fabric.archive_tag_retention_days, such as 200000, overflows time.Duration into a negative value. ExpiredArchiveTags then puts the cut in the future and expires every local tag, the opposite of the long keep the operator set."
    fix: "Clamp the days at a ceiling as well as the floor in Config.ArchiveTagRetention, for example `days := min(max(c.ArchiveTagRetentionDays, 1), 100*365)`, and change the doc comment and the template.yaml comment to name both bounds."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/housekeeping.go:181
    summary: "dropExpiredArchiveTags reads origin through remoteTagsUnder, whose ListRemote call sets no Deadline. A hanging origin therefore blocks Remove's foreground housekeeping until git gives up."
    fix: "Bound the read. Add a deadline parameter to remoteTagsUnder that is passed into its gitrepo.RemoteQuery as Deadline, with existing callers passing 0. Have dropExpiredArchiveTags pass a named constant such as `archiveTagListDeadline = 30 * time.Second`. A timeout takes the existing \"origin's archive tags are unknown\" path, which keeps every tag."
---

### [BLOCKING] Local archive-tag deletion breaks PATTERN-pair-remote

**Location:** `pattern/PATTERN-pair-remote.md` "Archive tags are kept", and the PATTERN.md line for `PATTERN-pair-remote`.

**Issue:** `dropExpiredArchiveTags` (`internal/fabricengine/housekeeping.go:189`) runs `git update-ref -d refs/tags/archive/...`.
The listed constraint says "archive tags stay", and its rule says "No code deletes an `archive/<slug>/*` tag, locally or on origin".
The diff updates only `PATTERN-fabric-boundary.md`, and no `Pattern-Departure:` trailer names the entry.
The board entry asks for exactly this deletion, so the constraint and the answer key conflict.
The constraint wins, and the rule must be amended in the same diff.

### [MEDIUM] Run reports lose every run older than the retention

**Location:** `internal/reportengine/source.go:78` (and `internal/gatecli/report.go:128`).

**Issue:** `reportengine.Open` and `readSlugFixers` list local archive tags only, and each tag is one run in every report.
Once a tag is dropped and its objects pruned, that run vanishes from runs, cost, timing, landed, fixers and raddle.
The `PATTERN-pair-remote` background itself notes that `lym report landed` reads these tags.
The board entry did not weigh this cost, so the parent decides.

### [MEDIUM] Tag age comes from the commit, not the tag

**Location:** `internal/fabricengine/housekeeping.go:175`.

**Issue:** `Dated: ref.Committed` is the committer time of the named commit (`internal/gitrepo/historyreads.go:28`).
A tip archived today on an old commit is past retention at once.
If origin holds it, it is dropped locally at the next compaction.
The board asks for the tag's own date and the operator's 30-day local keep.
A lightweight tag carries no date, so meeting the wording needs a design choice the parent makes.

### [MEDIUM] After-compaction figures are missing from the change description

**Location:** `_lym/landing/summary.md:45`.

**Issue:** The board's goal point asks for figures before and after.
The summary gives the before figures and states that the after figures need an installed build.
The branch cannot produce them without compacting the live stores, so the parent decides.

### [MEDIUM] The pruning gc is starved on a hub that is nearly always live

**Location:** `internal/fabricengine/housekeeping.go#housekeepStores`.

**Issue:** The single `Compacted` stamp is written after a geometric repack as readily as after a full gc.
After that, an idle removal the same day runs only `gc --auto`.
The pruning gc then waits for a day whose first due removal finds the hub idle.
The board entry describes the hub as live "nearly always", so the dropped tags' objects stay on disk.

### [MEDIUM] No test reaches the idle-hub full gc

**Location:** `internal/fabricengine/broadflows_test.go#TestRemove_ArchivesTheRecordsTipAndTearsThePairDown`.

**Issue:** The new assertions run only under the live probe, so only the geometric path is checked.
The full gc deletes objects and runs after tags are dropped, and no test asserts that the store stays whole after it.
I checked by hand that a full `git gc` after a geometric `--write-midx` repack removes the multi-pack index and leaves `git fsck --connectivity-only` clean on git 2.53.0.
No test pins that.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:60`.

**Issue:** The diff changes what every report command reads (F2), outside fabric.
The one-way door is correct: the diff deletes local refs and prunes their objects.

### [LOW] Remove's doc comment describes the old gc

**Location:** `internal/fabricengine/remove.go:77`.

**Issue:** It still says Remove runs `git gc --auto` in each store.

### [LOW] A huge retention overflows and expires every tag

**Location:** `internal/fabricengine/config.go#ArchiveTagRetention`.

**Issue:** `time.Duration(days) * 24 * time.Hour` wraps negative once days exceed about 106 000.

### [LOW] The origin read has no deadline

**Location:** `internal/fabricengine/housekeeping.go:181`.

**Issue:** `remoteTagsUnder` calls `ListRemote` with no `Deadline`, so a stalled origin holds up Remove's foreground path.

## Rejected

- `TestCompactionDue` as a narrow test to fold (tests lens, LOW): `PATTERN-fabric-core` asks for the rules in `fabriccore` to be tested at tier 0, and no broad test reaches a store that is not due. The test is the cheap pure-core table the rule calls for, not a duplicate.

## Focus departures

None.
Settled focus entries with no finding:
- Zero-value retention: production loads the template's 30 when the key is missing; only test `Config{}` values reach the one-day floor.
- Origin confirmation: `remoteTagsUnder` runs a live `git ls-remote`.
- Full gc after a geometric repack: verified consistent with a scratch repository.
- Two concurrent removals: their gcs serialise on git's `gc.pid`, and a failed run writes no stamp. This is no worse than the earlier `gc --auto` race.
- Repeated repack failures: they re-run the compaction on each removal. This costs time and loses no data.
