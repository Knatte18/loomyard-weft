```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I looked for the test row that would fail if that behaviour broke.

**Behaviour → test that pins it**
1. A worktree or local layer's `merge-in` is refused, and the refusal names `[review off trail]` and the command: `TestLoadConfig`, its two `merge-in` rows. Pinned.
2. A `merge-in` set in a task's `run_settings` is refused: **none**. The new `TestLookupTaskSettings` subtest writes `merge-in` into a worktree layer (`writeBeamLayer`), not into `RunSettings`. `TestPrepareRunSettings` now feeds `trail` only.
3. `LookupPullRequest` answers `merge-in` for a marked merge task in a beam, and reads the setting otherwise: `TestLookupTaskSettings`, the subtest "a beam's merge task lands by merge-in whatever its places set". Pinned.
4. The chain builder marks a merge-task slug `MergeTask`, in both `TaskSettingChainFromBoard` and `parentOfChain`: **none**. `TestTaskSettingChain` compares places through `placesOf`, which drops `MergeTask`.
5. `mergeParent` writes no `beam.pull_request` into `run_settings`: `TestMergeParent`, its `wantSettings`. Pinned.
6. `ReinterpretPullRequestMergeIn` flags a worktree's own file and its local file, leaves a kept value alone, and returns the hub file unchanged: `TestReinterpretPullRequestMergeIn`. Pinned. Its branch for an unreadable file: none.
7. The reinterpretation is registered after the others: `TestLookup_BeamCarriesThePullRequestModesReinterpretationAfterThePerTaskOne`. Pinned.
8. The legacy carry no longer writes `merge-in`: `TestCarryBeamTaskSettings`, the row "a merge-in carries nothing". Pinned.
9. Under review, `ready` opens a pull request when none is recorded: `TestMarkReady/ReviewWithNoneRecordedOpensThePullRequestAndWritesTheRecord`. Pinned.
10. Under review, `ready` pushes and updates a recorded pull request that is behind the beam's head: `TestMarkReady/ReviewWithARecordedOneBehindTheBeamsHeadPushesAndUpdatesIt`. Pinned.
11. Under review, a pull request GitHub reports `blocked` passes: `TestMarkReady/ReviewBlockedForItsApprovalWritesTheRecord`. Outside review it is still refused: `BlockedRefusedNamingTheOwedCheck`, which runs in the default mode `off`. Pinned. A blocked **draft** under review is still refused: none.
12. Under review, a beam whose origin allows no pull request, or with no commits, opens none: `ReviewWithAnOriginThatAllowsNoPullRequestWritesTheRecordWithNone` and `RulesRequiredWithNoCommitsBeyondItsParentWritesTheRecord` (land_test.go:717–722). Pinned.
13. `openForReview` passes on a failure of `prOpen`, `prUpdate`, `BeamHead` or the `Landing` re-read: none.
14. `reviewWait` covers each status, a trail beam, none recorded, an origin with no pull request, and a failed `Status` call: `TestReviewWait`. Pinned. The `side.API == nil` branch: none.
15. `beamLandReading` carries `AwaitsReview` into the dobby's reading: none.
16. `landBeam` posts one review-wait notice and lands once a reading passes: `TestLandBeam`, "a reading that awaits review posts one notice…". Pinned. The state is re-read from the file on every tick, so the persisted flag is exercised.
17. `landBeam` posts a refusal after a review wait; this branch moved from `record.Land != nil` to `record.Land.Refused`: **none**.
18. The queued landing of a `merge-in` lands by a true merge: `TestFinalizeQueue_EntryAndOutcome`, which now feeds the mode through the seam. Pinned, and no check is loosened.

**Findings**

- **MEDIUM | design** | `internal/hubgeom/tasksetting.go:74,100`
  No test pins that the chain builder marks a merge-task slug `MergeTask`. Reverting either line passes every test, and the merge task would silently lose its true merge.
  Evidence: `internal/hubgeom/tasksetting_integration_test.go:23-36`, where `chainPlace` and `placesOf` leave out `MergeTask`.
  Fix: add `MergeTask` to `chainPlace`, and add a `&lt;beam&gt;-merge-in` entry under the beam in `TestTaskSettingChain`.

- **MEDIUM | design** | `internal/dobbyengine/land.go:79-81`
  No row pins that a landing refused after a review-wait notice still posts the refusal. The guard `record.Land != nil &amp;&amp; record.Land.Refused` replaced `record.Land != nil`; reverting it swallows that refusal and no test fails.
  Evidence: `internal/dobbyengine/land_test.go:65-81` scripts only awaiting and passing steps with `Land` succeeding. The refusal subtests at :103 and :115 start with no review wait.
  Fix: add a subtest with steps awaiting then passing and a failing `Land`, and assert one refusal notice after the review notice.

- **LOW | design** | `internal/dobbyengine/tasksetting.go:85`
  No test feeds `merge-in` through a task's `run_settings`, although the summary claims a `run_settings` beam block refuses it.
  Evidence: the new subtest in `internal/dobbyengine/tasksetting_test.go` uses `writeBeamLayer` only, and `internal/configreg/runsettings_test.go:273` now uses `trail`.
  Fix: add a row whose head place's `RunSettings` sets `pull_request: merge-in`, with the refusal expected.

- **LOW | design** | `internal/beamcli/land.go:438`
  No row pins that a blocked **draft** under review is still refused.
  Evidence: `internal/beamcli/land_test.go` has no draft row; the grep for "Draft" matches only the `DraftDescription` seam.
  Fix: add a review row with `Draft: true` and `MergeableState: "blocked"`, expecting the refusal that names `lym beam pr update b`.

- **LOW | design** | `internal/beamcli/dobbydeps.go:1267-1273`
  No test pins that `beamLandReading` puts `reviewWait`'s address into `LandReading.AwaitsReview`, or passes its error on.
  Evidence: a grep for `beamLandReading` in `_test.go` files finds nothing.
  Fix: cover it where the dobby's deps are tested, or fold the reading into a tested function.

- **LOW | design** | `internal/beamcli/land.go:298-332` and `internal/dobbyengine/reinterpret.go:105-107`
  Three error paths have no row:
  - `openForReview` when `prOpen` or `prUpdate` fails;
  - `reviewWait` when `side.API == nil`;
  - the reinterpretation's line for unreadable files.

  Evidence: `TestMarkReady`, `TestReviewWait` and `TestReinterpretPullRequestMergeIn` have no such rows.
  Fix: add one row each to those tests.

Tool calls (I created no throwaway repositories):
1. A grep of the hubgeom, beamcli and dobbyengine tests for `MergeTask`, `beamLandReading`, the land-test subtests and the blocked or draft rows, to find which rows pin the new behaviour.
2. A grep of `land_test.go` for the mode defaults and the rows with no commits, and of the hubgeom chain test's comparison and the merge-in finalize tests, to settle coverage of the no-commit and true-merge paths.
3. `internal/hubgeom/tasksetting_integration_test.go:20-60`, to see whether `placesOf` compares `MergeTask`.
