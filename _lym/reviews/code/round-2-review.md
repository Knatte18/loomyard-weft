---
verdict: BLOCKING
findings:
  - id: F11
    severity: BLOCKING
    class: design
    location: internal/fabricengine/housekeeping.go#housekeepStores
    summary: "housekeepStores decides in fabricengine which compaction a store gets (full gc, geometric repack, gc --auto or nothing) and which stamp times a success writes, breaking PATTERN-fabric-core (rules only in fabriccore, tested at tier0; the engine holds broad flow tests only). Only CompactionDue moved to the core, so the corners the F5 fix added (compacted today but prune due, live with prune due, stamp after a geometric run) have no core row."
    fix: "In internal/fabriccore/housekeeping.go add an exported kind, for example `type StoreCompaction int` with the constants `CompactionNone`, `CompactionAutoGC`, `CompactionGeometric` and `CompactionFullGC`, and one rule `func StoreCompactionFor(compacted, pruned time.Time, found, othersLive bool, now time.Time) StoreCompaction`: with !othersLive and CompactionDue(pruned, found, now) or CompactionDue(compacted, found, now) it returns CompactionFullGC; with othersLive and CompactionDue(compacted, found, now) it returns CompactionGeometric; otherwise CompactionAutoGC when !othersLive and CompactionNone when othersLive. Give the kind a method or a second function that says which stamp times a success sets (Compacted for both daily kinds, Pruned for CompactionFullGC only, none for the others). In internal/fabricengine/housekeeping.go make housekeepStores read the stamp, ask StoreCompactionFor, switch on the answer to call compactStore (passing whether the kind is CompactionGeometric) or runAutoGC, and write the times the core names on success, with no `pruneDue` or `othersLive` branching of its own. In internal/fabriccore/housekeeping_test.go fold TestCompactionDue's rows into one tier0 table over StoreCompactionFor: never compacted live (geometric), never compacted idle (full gc), compacted an hour ago live (none), compacted an hour ago idle with pruned a day ago (full gc), compacted and pruned an hour ago idle (auto gc), record in the future live (geometric). Keep CompactionDue exported only if another package still calls it, else unexport it."
  - id: F12
    severity: LOW
    class: consistency
    carries: F2
    location: internal/reportengine/source.go:78
    summary: "The arbiter's ruling on F2 accepts reports that cover only the local archive-tag retention window and asks for a sentence saying so in internal/reportengine/doc.go's run-unit section. The PATTERN-pair-remote sentence was rewritten, but internal/reportengine/doc.go is untouched: its `# The run unit` section still says every archive tag whose slug parses is one run, with no word that local tags past retention are gone."
    fix: "In internal/reportengine/doc.go, under `# The run unit`, after the line `// Every archive tag whose slug parses is one run, so a reused slug yields one run per tag.`, add: `// Only the records repository's local archive tags are read, and a local tag older than fabric.archive_tag_retention_days may have been deleted, so a report covers only the runs whose tag is inside that window.` Wrap the config key in backticks if the surrounding comments set keys that way. No code change."
  - id: F13
    severity: LOW
    class: decision
    carries: F3
    location: internal/fabricengine/housekeeping.go#dropExpiredArchiveTags
    summary: "Held prior F3 (a tag dated by the committer time of the commit it names, not by its own date) has no added decision-record entry settling it, so the round's rules keep it open. The record's Rulings section already holds arbiter-r1-8dbf22, which accepts dating by the named commit with no fixer work."
    fix: "Leave the code in place; this is the run's parent's call. Either (a) accept dating an archive tag by the committer time of the commit it names, as the ruling arbiter-r1-8dbf22 already does, so a later round can resolve F3 by that record, or (b) date a tag by when it was made, for example by making archive tags annotated or keeping a creation record beside the compaction stamp, and pass that date as ArchiveTagCopy.Dated."
  - id: F14
    severity: LOW
    class: decision
    carries: F4
    location: _lym/landing/summary.md:45
    summary: "Held prior F4 (the change description gives only the stores' before figures) has no added decision-record entry settling it, so the round's rules keep it open. The record's Rulings section already holds arbiter-r1-06e775, which accepts after figures recorded after the first compaction by the installed build."
    fix: "Leave the code and the description as they are; this is the run's parent's call. Either (a) accept after figures taken once the installed build's first daily compaction has run, as the ruling arbiter-r1-06e775 already does, or (b) have the operator run the compaction on the live stores before landing and add the after figures to the description's Store figures bullet."
prior:
  - id: F1
    status: resolved
    answer: "PATTERN-pair-remote's rule now forbids only deleting an archive tag on origin and allows only housekeeping.go to delete a local one past fabric.archive_tag_retention_days that origin holds at the same commit; the PATTERN.md line says only housekeeping expires local archive tags. That matches dropExpiredArchiveTags, which lists local archive/ tags only and deletes through update-ref with the expected commit."
  - id: F2
    status: open
    answer: Ruled in scope, but internal/reportengine/doc.go still lacks the sentence the ruling asks for; carried as F12.
  - id: F3
    status: open
    answer: Held, and no entry was added to the decision record; carried as F13, which notes the ruling arbiter-r1-8dbf22.
  - id: F4
    status: open
    answer: Held, and no entry was added to the decision record; carried as F14, which notes the ruling arbiter-r1-06e775.
  - id: F5
    status: resolved
    answer: compactionStamp carries Pruned apart, written only after a successful full gc, and an idle removal runs the full gc once Pruned is a day old even after a geometric repack that day.
  - id: F6
    status: resolved
    answer: The DiscardsAnUnlandedTaskBranchUnderAnArchiveTag subtest builds a fresh hub with no in-flight probe, so its removal runs the full gc; it asserts the expired pushed tag is gone, the commit graph that gc writes stands, and git fsck --connectivity-only passes in both stores.
  - id: F7
    status: resolved
    answer: The blast radius reads hub.
  - id: F8
    status: resolved
    answer: Remove's doc comment now says it compacts each store, that a daily compaction drops expired local archive tags origin holds and repacks, and that gc --auto runs between those while no other pair is live.
  - id: F9
    status: resolved
    answer: ArchiveTagRetention clamps the days to between 1 and 36500, whose hours fit time.Duration, and the template comment names both bounds.
  - id: F10
    status: resolved
    answer: remoteTagsUnder takes a deadline passed to RemoteQuery.Deadline, which gitrepo honours through runCheckedWithin; dropExpiredArchiveTags passes archiveTagListDeadline (30 s), and a timeout or failure keeps every local tag.
---

### [BLOCKING] Compaction choice and stamp rules live in the engine

**Location:** `internal/fabricengine/housekeeping.go#housekeepStores`

**Issue:** PATTERN-fabric-core binds a fabric verb's rules to `fabriccore`, with tier0 rows for each corner and only broad flow tests in the engine.
The diff moves `CompactionDue`, `ExpiredArchiveTags` and `DroppableArchiveTags` into the core.
The rule that picks the compaction stays in `housekeepStores`: `pruneDue := !othersLive && CompactionDue(stamp.Pruned, ...)`, the `pruneDue || CompactionDue(stamp.Compacted, ...)` branch, the `gc --auto` fallback, and the update that writes `Pruned` only when no other pair is live.
That is the logic the F5 fix added, and it is exactly what the round's focus asks about.
The broad test reaches two of its paths, geometric under a live probe and full gc on a fresh idle hub.
No test covers the others: a second removal the same day that must skip, an idle removal after a same-day geometric repack, or the stamp left after a geometric run.
The pre-existing skip-when-live check also sat in the engine, but this diff turns it into a multi-branch rule.

### [LOW] Report scope sentence the F2 ruling asks for is missing

**Location:** `internal/reportengine/source.go:78`

**Issue:** The arbiter's ruling arbiter-r1-6c90cf has the fixer add a sentence to `internal/reportengine/doc.go`'s run-unit section and rewrite PATTERN-pair-remote's `lym report landed` sentence.
The pattern sentence now reads "`lym report landed` reads the local ones".
No commit in the range touches `internal/reportengine/doc.go`, and its `# The run unit` section still implies every archive tag ever made is a run.

### [LOW] Archive tag dated by its commit, held for the parent

**Location:** `internal/fabricengine/housekeeping.go#dropExpiredArchiveTags`

**Issue:** The format's held-finding rule lets a held finding resolve only by quoting an entry added to the decision record, and none was added.
The record's Rulings section accepts the behaviour (arbiter-r1-8dbf22), and the rubric says a ruled finding is not raised again.
The two rules conflict, and the round's validator enforces the held-finding rule, so the finding stays open.
It is lowered to LOW because the code matches the ruling.

### [LOW] After figures absent from the change description, held for the parent

**Location:** `_lym/landing/summary.md:45`

**Issue:** The same conflict as F13 applies: the ruling arbiter-r1-06e775 accepts the gap, but no entry was added to the decision record, so the held finding stays open at LOW.

## Focus

- **pair-remote vs. code.** The rule and its PATTERN.md line match the code.
  `TagRefs(fabriclayout.ArchiveTagPrefix)` lists only local `archive/` tags, and `archive-owner/` tags do not match that prefix.
  The delete is a local `update-ref -d` with the expected commit, and nothing pushes a deletion to origin.
- **Pruning on a live hub; stamp times.** The full gc runs only on a removal that finds no other pair live, and then at most once a day per store.
  A failed run writes no stamp, so the next removal retries.
  A geometric run writes `Compacted` only.
  A full run writes both times.
  The file header and PATTERN-fabric-boundary's Store housekeeping bullets describe this correctly; where the rule lives is F11.
- **Idle-hub test.** `DiscardsAnUnlandedTaskBranchUnderAnArchiveTag` reaches the full gc on a fresh hub with no probe.
  It asserts the tag is gone, the commit graph stands and fsck passes in both stores.
- **Retention and origin read.** The 36500-day clamp is about 3.15e18 ns, inside `time.Duration`.
  The origin read is bounded at 30 s, and a failure or timeout keeps every tag.

## Rejected

- Two compactions of a store in one day (a geometric repack, then a full gc on a later idle removal) reads against the entry's "at most once per repository per day".
  F5 asked for exactly this, the summary states it, and with one daily slot a hub that is nearly always live would almost never prune.
  An incremental round can raise it only at BLOCKING, and it is not.
- The housekeeping git calls run inline in the seam call, not as registry actions.
  That predates this diff.
