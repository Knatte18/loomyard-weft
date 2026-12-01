---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Restored all five tests as proposed, except TestPull_NoSurvivingAnchorAborts: instead of giving buildReconcileFixture its initWarpSHA return back and editing every caller, the test derives the same commit as the parent of warpSHAs[0] (gitkit.RevParse(warpPath, warpSHAs[0]+\"^\")). The fixture's first loop step adds exactly one warp commit on top of the commit initWarpSHA named, so the value is identical and no caller changes."
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer-report, code review round 1

F3 is a `decision`-class finding held by the parent, so it is left out.

## Changes

- **F1** (commit `5ba1433c1`, one commit with F4, F5 and F6, which share `builderbudget_test.go`):
  - `internal/fabricengine/pusherreads_integration_test.go`: restored `TestTipsOnOrigin` and the header's mention of `TipsOnOrigin`.
  - `internal/fabricengine/codetip_integration_test.go`: restored `TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory` and the header sentence naming the answers `HeadContains` keeps.
  - `internal/fabricengine/hubworkspace_integration_test.go`: restored the `NamesHubFileFoldersByTheInstalledNamer` subtest, ahead of the parallel subtests, and the header lines naming the namer's process-global state.
  - `internal/fabricengine/add_adoptonly_integration_test.go`: added one subtest, "answers a weft an archive tag covers with ErrNotLive and creates nothing", asserting `ErrPairNotLive`, `*ErrNotLive{Branch: records branch, Records: true}` and `requireNothingCreated`.
    It inlines the old `requireNotLive` assertions, so that helper stays deleted.
  - `internal/fabricengine/pull_integration_test.go`: restored `TestPull_NoSurvivingAnchorAborts`, with `initWarpSHA` derived as described in the disposition above.
  - `internal/fabricengine/builderbudget_test.go`: `builderCallCap` set to 2035, the count `TestEngineTests_StayWithinTheBuilderCallCap` reported.
  - `_lym/landing/summary.md` (not committed, under `_lym`): figures updated to 473 test functions, 2,035 calls, 3,065 lines deleted and 356 added; the cap value updated; the restored reads added to the close-calls list. `lym loom validate-description` passes.
  - Red-checks, each by breaking the engine code, running the test through `lym gate test --tier 1`, then restoring it with `git checkout`:
    - `TestTipsOnOrigin`: `HoldsTip` forced false in `pusherreads.go`; the `BothTipsPushed` and `CodeBranchWithItsTrackingRefDeletedReadsHeld` rows failed with `TipsOnOrigin() = false, <nil>; want true, nil`.
    - `TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory`: kept-answer branch disabled in `warpforward.go`; failed with `= (false, <nil>); want (true, nil)`.
    - `NamesHubFileFoldersByTheInstalledNamer`: namer ignored in `hubworkspace.go`; failed on the namer hub path and the folder names.
    - The `ErrNotLive` subtest: `Records: true` changed to `false` in `add.go`; failed with `Records:false`.
    - `TestPull_NoSurvivingAnchorAborts`: `ErrNoSurvivingAnchor` replaced by `ErrWarpDivergedUnpushed` in `pull.go`; failed on the error.
    - The gate ran all five together, and each one failed. `git status` afterwards showed only the intended files.
- **F2** (commit `971b25bb3`): `pattern/PATTERN-single-repo-hub.md` line 15 now cites `TestPrimaryWeftBranch`, not the deleted engine test.
  The self-check later named each test's package (see below).
- **F4, F5, F6** (in `5ba1433c1`, plus `e79fd7d83` for the self-check follow-ups):
  - `internal/fabricengine/doc.go` and the `builderbudget_test.go` header carry the proposed sentences.
  - `scankit.RequireFloor(t, total, 1, ...)` added to the cap test after the `scanned` floor.
  - `_lym/landing/summary.md` line 11 reads "Some tables or subtest groups left with one case were flattened into a plain test body."
- **Self-check follow-ups** (commit `e79fd7d83`):
  - The new `doc.go` sentence is split into two sentences, one per line ("It never pins a rule a core row decides."), so no line reaches 120 characters and none wraps mid-sentence.
    The first split, a break at the comma before "never", was flagged as a wrapped line by the gate and replaced in commit `e79fd7d83`'s follow-up.
  - `pattern/PATTERN-fabric-core.md` carried the same false "one test per action kind and one seam test per flow shape" claim; it now lists the git effect, flow, guard, lock and interleaving shapes.
  - `pattern/PATTERN-single-repo-hub.md` line 15 names the package of each of its two tests.
- `lym gate test ./internal/fabricengine --tier 0` passes after the last commit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `doc.go` line over 120 characters: fixed.
- fix-consistency, LOW, `PATTERN-fabric-core.md:73` states the corrected claim as fact: fixed.
- fix-consistency, LOW, `PATTERN-fabric-core.md:76` agrees with the cap test's message: no change needed, the wording holds.
- fix-proposal, LOW, `doc.go` line over 120 characters: duplicate of the fix-consistency finding, fixed.
- fix-proposal, LOW, `PATTERN-single-repo-hub.md:15` possessive reads as covering both tests: fixed.
- fix-affected-set, MEDIUM, `PATTERN-fabric-core.md:73-74` states the corrected claim as fact: duplicate of the fix-consistency finding, fixed.
- fix-affected-set noted `docs/benchmarks/test-redundancy.md` still names the deleted test; it is a measurement report, exempt from staleness.

## Disputed

None.

## Deferred

None. F3 is held by the parent.

## Rulings

None.
