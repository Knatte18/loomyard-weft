```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced what it forces outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **`hubforge.Shape` gains `OneRepository`, and `name()` gets the mark.**
   - Set: `shapeRegistrations`, `shapeRegistration` (via CopyHub and SharedHub), the `Shapes()` doc, every outside `Shape` literal (all keyed), `doc.go`, and `pattern/PATTERN-test-isolation.md` Hub fixtures.
   - Covered. No test asserts a shape name string.
2. **`requireBoardAtUpstreamTip` and `commitRelocatedBinding` change signatures, and `hubTemplate.boardPushRefspec` is added.**
   - Set: the only callers are inside `template.go`; grep finds no other caller.
   - The failure message changed. The failing-build tests in `internal/hubforge/template_test.go:322` and `:325` assert the substring "is not the tip", which still matches.
   - Covered.
3. **`Registration.Build` doc rewords "pushes nothing else into the records bare" to "…to the board's upstream".**
   - Set: the doc.go text, the PATTERN-test-isolation bullet (updated in the diff), and registrations that push non-board branches into the records bare (`takeoverRunHub`).
   - Covered. No stale copy of the old wording is left anywhere: grep for the old wording finds nothing in `internal`, `pattern`, `PATTERN.md` or `docs`.
4. **`NewOneRepoHub` stays.**
   - Set: other callers in fabriccli, ideengine, battencli and boardengine (D3's `boltreplay_integration_test.go:536`) are untouched.
   - Covered. The doc.go line says it stays.
5. **fabricengine helper signatures.**
   - Set: `newSyncPair(t)`, `newBroadTakeoverHub(t)` and `removedPair(t)` lost their slug parameter, and `addBroadPair`, `addBroadPairWith`, `commitFile`, `headBranch` and `syncGit` now take `testing.TB`.
   - Covered. Every caller is updated: `broadflows_test.go:90`, broadsync, broadrescue, broadlocks and broadmerge. The remaining per-test `addBroadPair` callers compile against the wider type.
6. **`builderCallCap` lowered from 66 to 65.**
   - Set: the call-site count. It is 66 at the base and 65 at HEAD by grep, matching the summary and the commit message.
   - Covered.
7. **Process-global seam order.** The Hub fixtures rule says a test copies its hubs before installing a process-global seam.
   - Set: `TestPushPairAnchored` now copies before `RegisterBoltReplayer`. These tests copy before they set their seam or hook: `TestRequiredSeams_RefuseAVerbBeforeItActs`, `TestTakeOverRun_LandsTheEntryOnATipPushedWhileItsPushWasRejected` and `TestDropLocal_KeepsACommitMadeAfterItTaggedTheTip`.
   - In pairteardown, `boardkit.InstallReplay` now comes after the copy in `TestReadRunPulled`, `TestReadRun_ListingAndCache`, `TestPushRun_StopsShortOfAHeldRecordsCommit` and `primeAhead`. landingshed installs no replay.
   - Covered.
8. **pairteardown helpers split.** `wireHandOverFixture`, `startLivePair` and `addLocalWork` are new, and `plainPairShape` is shared across files.
   - Set: the remaining `addHandOverFixture`, `addLivePair` and `addPairWithLocalWork` callers (`leftover_integration_test.go:348`, the later flow steps), and the file headers of the leftover, handover, runread and teardown files.
   - Covered. The leftover header was updated, and the others still describe flows that are one hub per flow.
9. **landingshed.** The `write` closure and local `file` type are replaced by the file-level `writeWithParents` and `trackedFile`.
   - Set: all former uses in the file are replaced, and the file header's line that the pairs come from the hubforge fixture still holds.
   - Covered.
10. **Research outcome (D9).**
    - Set: the study preamble, the README index entry, and the study body's mentions of `NewOneRepoHub` at `test-git-call-sources.md:91` and `:218`. Those are a historical record of the measured run and need no change.
    - Covered.
11. **Declared PATTERN changes.** This round declares none, and the edit to the background file is no `PATTERN.md` change. The `PATTERN.md` one-liner for `PATTERN-test-isolation` needs no change.
    - Covered.
12. **Commit messages and departures.** No commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. The commit message claims (cap falls to 65, second clone of the squash flow stays per test) match the diff.
    - Covered.

**Findings:** none.

**Throwaway repositories:** none created.

**Tool calls:**
1. Grepped for callers of the changed template.go internals, for the old Build-contract wording, for other `NewOneRepoHub` callers, and for the `PATTERN.md` test-isolation line. The manifest held only the definitions, not the repository-wide callers or docs.
2. Grepped tests for shape-name, failure-message and `OneRepository` assertions, and the study for builder-cap mentions. I needed the tests that assert the changed message or name.
3. Read the headers of the changed test files and the `removedPair` callers, plus the `syncPair` and `broadTakeoverHub` type docs. This checked file headers and type docs outside the diff's hunks.
