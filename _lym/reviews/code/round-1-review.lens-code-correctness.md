```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed test functions, branches and helpers.

**Each function or branch, the case I ran, correct or not**

- `primedPair.Build` (`internal/pairteardown/handover_integration_test.go:57-72`): case is a plain pair, a push, then one code and one records commit. Correct: `CopyRegistered` carries the pushes and the unpushed commits into each copy (`hubforge/template.go:486-497`).
- `newHandOverFixture` with `plantTakeover=false` and `true` (`handover_integration_test.go:76-106`): correct. Each call takes its own copy, the takeover goes on the pair's records branch only when the flag is set, and the sleeper is registered under `pair`.
- `writeLocalBattenRecord` (`handover_integration_test.go:130-138`): case is Paused at `Land` with a pause intent. Correct. `HandOver` and `HandOverOwnedElsewhere` never branch on `CurrentProducer` (`pairteardown/handover.go:239-333`). `droppedIntents` reads only `PauseIntent` and `Cancel` (`handover.go:377-385`), so the `Land` row changes no result in the inside-pair and stale-tracking-ref steps that also call it.
- `OwedCommitsAndArchiveTags…` (`handover_integration_test.go:211-248`): case is the primed records commit and the uncommitted files. Correct and able to fail. The origin records tip has to move from the primed push to `recordsHead`, and `pushOwedRunCommits` pushes it (`handover.go:354-373`).
- `ATakeoverEntryOnOriginPushesNothingFirst…` (`:250-269`): correct and able to fail. The pair holds an unpushed records commit, so any push made first would move `before`.
- `AnEmptiedOriginRecordIsReportedWithItsPlace` (`:271-289`): case is the prime records pushed, then an empty status committed on the bare. Correct. `readOriginBattenStatus` returns `parse &lt;rel&gt; at &lt;tip&gt;` (`handover.go:340-352`) before any push.
- `AFailedPushReturnsItsError…` (`:291-319`): correct. The hook refuses every records push, and the primed records commit makes a push necessary.
- `TestPushRun_StopsShortOfAHeldRecordsCommit` with the opening push removed (`:337-444`): case is primed code and records commits plus below, held and after. Correct. The first held push carries `records-file` and `below` and stops at `below`, and the code side pushes `code-file`. The assertions read `below` and `after`, and neither depends on the removed push.
- `InsideThePair…AndTheNoticeNamesALocalPauseIntent` (`:489-518`): correct. The prime records are pushed, and the local pause intent is absent from origin's zero status, so one notice names it. The second `PushRun` meets the takeover again and pushes nothing.
- `AStalePrimeTrackingRef…` (`:520-535`): correct. It now pushes the prime records itself where the old flow relied on an earlier step, and origin holds `local`, so no intent is named.
- `mergeIntoPrime` and its two steps (`:539-576`): correct. Both now read `f.h`, a copy per step.
- `primeAhead` with `f.slug` in place of `takenOverSlug` (`:582-600`): correct. The slug is the same as before (`TemplatePairSlug`).
- `orphanHub` (`leftover_integration_test.go:72-78`): case is the primed pair plus `local.txt` and `uncommitted.txt`. Correct. The archive covers the code pair alone (`leftover.go`, `RemoveOrphanPair` above `:98`). The code origin then gets exactly one tag holding `local.txt` and `uncommitted.txt`. The refusal steps run their checks before the archive, so the records-side commit masks none of them.
- `TestRemovalsOfAReviewPair` over `plainPairShape` (`:221-276`): correct. The extra pair `pair` appears both before and after in the `for-each-ref` comparison.
- `TestRemoveBenchPairs`, first call (`:301-329`): correct. `ta-b3` is dropped from it, and the exact removed set is `[ta-b1]`.
- `TestRemoveBenchPairs`, second call (`:331-353`): correct in its result, but weaker, see finding 2. `ta-b3` holds nothing origin lacks, so `ArchiveOwnerTips` pushes no tag for it. Removed is `[ta-b3]`, then `ta-b4` fails (`leftover.go:98-165`).
- `ReadRunReadsTheSameStateWithoutTheCache` over the template pair (`runread_integration_test.go:1091-1130`): correct. The step rewrites the status itself, and the hold from step one is hub-wide in both the old and new layouts.
- `TestDobbyRuns_ReadsEveryRunOfOneHub…`, seed loop (`dobbypairanchor_test.go`, diff lines 129-135): the map iterates in random order. Correct: `seedBattenRun` writes `{}`, then `writeTextFile` overwrites it with the run's status. `AddPair` order is irrelevant.
- `PairPresent` for `landed`, `unreadable` and `pairless`, which have no pair: correct. It is `markerExists(pair.WorktreePath())` (`battencli/dobbyreads.go:453`), so a pair never added reads the same as a removed one.
- `ReachedParent` for `running` with no pair: correct. The value is read only when the batten state is paused (`dobbyreads.go:476-479`), so `false` is still caused by `running`, as in the old test.
- `LandingsCountOnlyThisMachine` in the shared hub: correct and able to fail. `landed` and `unreadable` carry no machine stamp, the `DeepEqual` against `[here renamed]` is exact, and the earlier step restored the `broken` marker to `.`.
- `RelayRunState…` over the single pair `unlanded` (diff lines 374-465): correct. Each row removes `runDir` and rewrites the status, so the Undecided row cannot see the Decided row's file. `pairRunState` reads only the pair's child status (`beamcli/dobbyrelay.go:144-175`).
- `UnreadableChildRecipeFailsTheWholeListing`: correct. It runs last, and its directory makes the listing fail on `ahead`.
- `TestArchiveOwnerTips…`, beam archive after prime archive (`ownerarchive_integration_test.go`, diff lines 703-775): not correct, see finding 1.
- `TestHubLandDeps_PushBeamRefuses…` over `beamHub` (`deps_integration_test.go:31-90`): case is `b` added with `SkipPush`. Correct. The first `PushBeam` pushes `b` and returns `pushed`, and every later assertion is relative to `pushed` and `tip`.
- `TestHubIntakeDeps_ReadsTheBoard` over `taskHub`/`task1`: correct, the same shape under a different slug.
- `newAwaitHub` (`aheadawait_integration_test.go:68-72`): correct. It runs the same `push -q -u origin HEAD` on the copy that the dropped template ran.
- `newRunsFixture` over `queueHubRegistration` with `one`, `two`, `three`, `fourth` (`runshub_helper_test.go:19-22`): correct. The pairs branch from the pushed prime and carry the same work commit that `parentFixture.work` makes (`landlocally_integration_test.go:52-54`). No `addRun` slug (`beam`, `member`) collides with a run of `queueRuns`.

**Findings**

1. BLOCKING, design.
   - Location: `internal/beamcli/ownerarchive_integration_test.go:767-772` (diff lines 767-772).
   - Summary: the check that a beam archives only its own pair can no longer fail.
   - Case run: suppose the beam's archive wrongly adds the prime's pair `root` or the run `r`. `OwnerArchiveTagName(slug, tip)` is deterministic, and the tips are unchanged since the prime archived them. The wrong tags therefore have the same names as tags already on the code origin, so `archiveOwnerTagsOnCodeOrigin` still returns `[b r root]` and the test passes.
   - The old subtest `ABeamArchivesOnlyItsOwnPair` ran on a fresh copy, wanted exactly `[b]`, and caught this.
   - Evidence: `ownerarchive.go:24-57`, where the pairs come from `DobbyRuns` under the worktree's geometry and the tag name comes from slug and tip.
   - Fix: delete the prime's tags from `h.CodeBare` between the two archives, or run the beam archive first and assert `[b]`, and check the prime's set after.
2. LOW, design.
   - Location: `internal/pairteardown/leftover_integration_test.go:331-353`.
   - Summary: the second bench call's archived pair now holds nothing origin lacks, so `ArchiveOwnerTips` pushes no tag for it.
   - Effect: the call no longer shows that a pair with work is still archived and removed while the code origin refuses another bench pair's tag. The old `tb-b1` had local work, so its tag push ran past the refusing hook. Removed equals `[ta-b3]` now holds whether or not the archives go out per pair.
   - Evidence: `leftover.go:98-165`, which archives one pair at a time.
   - Fix: give `ta-b3` local work, or note that only call 1 covers archiving.

Tool calls: none beyond the inherited context. I created no throwaway repository.
