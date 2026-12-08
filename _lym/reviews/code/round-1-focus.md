---
round: 1
focus:
  - "Board entry's 'first run after landing ... report the counts and sizes before and after in the change description': _lym/landing/summary.md gives before figures only and says the after figures need an installed build. Settle whether the diff leaves this unmet, and whether it is a fixable scope gap or a decision for the parent."
  - "Retention date: the board entry asks for the tag's age 'read from the tag's own date'; dropExpiredArchiveTags in internal/fabricengine/housekeeping.go dates a lightweight archive tag by its commit's committer time. Settle whether a tip archived today on an old commit (such as a discarded task branch) loses its local tag on the next compaction, well inside 30 days, and whether that breaks the operator's 30-day keep."
  - "Zero-value retention: Config.ArchiveTagRetention floors ArchiveTagRetentionDays to one day. Trace how Topology.cfg is loaded (NewTopology callers, the layered load against template.yaml) and settle whether any route, a hub or machine file without the key or a test Topology, reaches housekeeping with 0 and so deletes tags after one day instead of 30."
  - "Origin confirmation: settle whether remoteTagsUnder reads origin live or a cached or saved record, and so whether DroppableArchiveTags meets 'never one whose push to origin is not confirmed'."
  - "Concurrency of compactStore: two removals at once each read the stamp under its lock but compact outside it. Settle whether a full gc in one can overlap a geometric repack or gc in the other, or overlap the removing pair's own still-running git, and whether the idle-hub full gc can prune an object a concurrent step still needs."
  - "Full gc after a geometric repack: settle whether `git gc` (repack -a -d) with the multi-pack index the live-hub path wrote leaves the store consistent, and whether the gc path, which prunes, has any test reaching it; the broad test drives only the live-hub geometric path."
  - "Stamp semantics: the stamp is written only when the repack succeeds, never on a tag-drop failure. Settle whether a store whose repack keeps failing runs the full compaction on every removal, and whether a removal that is not due but whose hub is live gets nothing, as the docs say."
  - "Test economy: compare TestExpiredAndDroppableArchiveTags and TestCompactionDue in internal/fabriccore with the WithRemote subtest of TestRemove_ArchivesTheRecordsTipAndTearsThePairDown. Settle which cases the broad test already holds and which narrow cases (the tag at the cut, the moved commit, the clock set back) earn their own test under the rubric."
  - "Docs against code: check the PATTERN-fabric-boundary.md rule and Store housekeeping text, both package docs and the template.yaml comment against the code, including the claim that the engine parses no git output and that tag deletion 'is no primitive' under the destruction gate."
  - "Merge danger: the diff deletes local refs on both stores and changes git's pack layout (multi-pack index). Check the one-way door against that, and whether the blast radius 'fabric' covers what the diff can break."
---

The board entry is the measuring stick; the decision record's other sections are empty.
The diff is one commit touching fabric housekeeping, its config key, docs and two tests.
