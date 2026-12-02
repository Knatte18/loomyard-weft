```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens review of the diff 762fdbfba..HEAD.

**Affected set, per change**
- **Deletion of every narrow engine test file.**
  - `cmd/lym/cwdmutation_test.go` subject entry and `//lym:watch` are covered by the diff.
  - `tools/sandbox/SANDBOX-FABRIC-SUITE.md` pointer to `clone_adopt_test.go` is covered.
  - `docs/overview.md` test-suite paragraph is covered.
  - No `.go`, `PATTERN.md`, `contracts/` or `cmd/` file names a deleted test file path; only `docs/research/**` does, and measurement reports are exempt.
  - `pattern/PATTERN-run-fsm.md` and `pattern/PATTERN-single-repo-hub.md` still name deleted tests as rule holders. **Not covered** (F1).
  - Production comments and seams in `internal/fabricengine` that describe tests swapping them. **Not covered** (F2).
  - `internal/hubforge` comments that justify their design by the deleted live-state matrix. **Not covered** (F3).
  - `internal/fabricengine/mergeerrors.go:3` names `TestMergeReasons`, which still exists in `internal/fabriccore/merge_test.go:20`. Covered.
- **`export_test.go` cut to the names the broad tests read.** It is package-internal and has no reader outside `internal/fabricengine`. Covered.
- **`testmain_test.go` drops the teardown stand-in.** No other reader. Covered.
- **`doc.go` Test layout rewrite.** It documents only its own package. Covered.
- **`builderCallCap` 1975 → 63.** It is read only by `TestEngineTests_StayWithinTheBuilderCallCap`. Covered here; whether 63 equals the measured total is the handler's or code-tests' check.
- **Rig `traced`/`tracedErr` and the `FABRICENGINE_TRACE2_ROOT` switch.** The rig header documents it, and the summary describes it the same way. Covered.
- **Commit messages and departures.** No commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. Nothing to judge under that bullet.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.
- **Stencil wording.** No stencil is changed.

**Findings**

1. **MEDIUM · consistency · `pattern/PATTERN-single-repo-hub.md:15,31,44-47,59-62` and `pattern/PATTERN-run-fsm.md:42,54,69,81`**
   - Summary: both rule background files still name engine tests the diff deletes as the tests that "hold" their rules. None of these tests exists anywhere any more:
     - `TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable`
     - `TestOriginNamespaceAt`
     - `TestOneRepositoryPair_RecordsLiveInTheNamespace`
     - `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace`
     - `TestOneRepositorySecondMachine_AdoptPullAndReplay`
     - `TestOneRepositoryMerge_LeavesNoRecordsOnTheCodeBranch`
     - `TestCloneHub_OneURLRefusals`
     - `TestCloneSingleRepo_SeedsTheNamespace`
     - `TestCloneOneURL_JoinsTheNamespacedHub`
     - `TestCloneSingleRepo_FailedSeedPushLeavesNothing`
     - `TestPushPairAnchored_PushesBothSidesRetriesAndReportsEachSide`
     - `TestHandOverTips`
     - `TestOriginCodeTip`
   - The rule documents now point at guards that are gone. The diff should name the broad test that now holds each rule, or drop the citation where no test holds it.
   - Evidence: `pattern/PATTERN-single-repo-hub.md` lines 15, 31, 44–47 and 59–62; `pattern/PATTERN-run-fsm.md` lines 42, 54, 69 and 81. A `func <name>` search over `cmd` and `internal` `*_test.go` finds none of them.

2. **LOW · consistency · `internal/fabricengine/commit.go:49`, `destroy.go:1307`, `junction.go:417`, `corrindex.go:4`, `add.go:31`**
   - Summary: these production doc comments say tests swap or use these seams, and they no longer do:
     - `spawnDetachedPushFn` "tests swap it for a recorder"
     - the `refill` field "tests use it to play a late writer"
     - "the split exists so that … can be tested against a synthetic junction slice"
     - corrindex "keeps its tests untagged"
   - These package-level test hooks now have no setter in any test: `addBeforeWeftReplaceHook`, `archiveTagPushHook`, `detachedPushHeldHook`, `housekeepHook`, `hubWorkspaceBeforeLockHook`, `owedTipPushedHook`, `removeAfterLockHook`, `removeAfterTeardownHook`, `removeBeforeWeftDeleteHook`, `scratchBeforeLinkHook`, `seedPushHook`, `spawnDetachedPushFn`, `takeoverBeforePushHook`, `teardownChildReadHook`.
   - The deleted `export_test.go` set them at base (`git show 762fdbfba:internal/fabricengine/export_test.go`, lines 438 and 964–968). They are now dead seams whose comments are false.
   - Fix: correct the comments in this diff, or record the seams for the production cut that follows. The task declares no engine production change in this part.
   - Evidence: `internal/fabricengine/commit.go:49`, `destroy.go:1307`, `junction.go:417`, `corrindex.go:4`; grep of the hook names over `internal/fabricengine/*_test.go` finds 0 files each.

3. **LOW · consistency · `internal/hubforge/hub.go:441` and `internal/hubforge/seed.go:60`**
   - Summary: both comments justify their design by "the live-state matrix's pairs" and "fabric's live-state cells". The diff deletes that harness, and drops it from `doc.go` and `docs/overview.md`. The reasons are now stale and should name the broad tests or the destruction gate test.
   - Evidence: `internal/hubforge/hub.go:441`, `internal/hubforge/seed.go:60`.

**Housekeeping**
- I created no throwaway repository.
- My first tool call wrote `.scratch/deleted-names.txt` through a redirect, which may stand. Please remove it by its literal path.
- I also wrote `del.txt`, `stems.txt`, `tests.txt` and `hits.txt` under the session scratchpad, `/tmp/claude-1000/-home-knatte-Code-loomyard-LYMHUB-fabric-tests-flows/7e1fa4f7-3705-4fec-a55a-7f794dde712f/scratchpad/`.

**Tool calls**
1. Grep by basename for references to the deleted test files. The manifest has no repository-wide search.
2. Path-qualified grep for deleted files, plus a "live-state" or "sabotage" grep. Needed for doc, guard and comment references.
3. Read the `hubforge` comments, the engine production comments that mention tests, and the guard watch lines. These are one hop beyond the manifest.
4. Read `TestMergeReasons` callers, the corrindex/junction/commit/destroy/add comments, the old `export_test.go` seam setters, and the deleted test names cited in rule docs. Needed to find stale citations.
5. Narrowed the deleted-test citations to `pattern/` and listed the old `export_test.go` hook assignments. The manifest lacks both.
6. Read the cited `pattern/` lines and counted test setters per hook. Needed to confirm F1 and F2.
