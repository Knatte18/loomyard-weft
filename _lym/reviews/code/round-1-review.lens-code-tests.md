```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **A failed worktree commit keeps a commit that landed, and restores and skips when a merge began.** Pinned by the `classifyCommitFailure` rows in `decide_test.go:460`. The tier1 `TestEnsure_FailedPairCommitKeepsAConfigFileWrittenBesideTheWalk` still covers the walk side.
2. **A restore after a failure puts back only the walk's own writes, so an operator's override keeps its bytes.** Pinned by `snapshot_test.go:758` and the tier1 failed-pair-commit test.
3. **A mid-merge worktree is not written or committed, and the stamp stays absent.** Pinned by `TestEnsure_ConcurrentWalksCommitOnceAndSkipAMidMergeWorktree`.
4. **A mid-merge prime takes no beam move commit.** Only the pure decision is pinned (`TestPrimeTakesBeamMove`, row `MidMerge`). Nothing pins how `moveBeamDefaultsToPrime` reads `MergeBlocked` and passes it on. → Finding F1.
5. **An uncommitted or untracked prime `beam.yaml` is never folded into the move commit.** Pinned by the `UncommittedEdit` and `UntrackedFile` rows of tier1 `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove`.
6. **A beam setting leaves the board only once the prime's upstream holds it.** Pinned by tier1 `TestEnsure_MovesTheHubsBeamSettingsIntoThePrime` and `TestPlanBeamMove`.
7. **A skipped or held-back step leaves the stamp stale.**
   - The method is pinned by `TestWalkOutcome_AnySkippedStepLeavesTheStampStale`.
   - The walk side is pinned for these steps:
     - hub-wide skip: `TestEnsure_WithoutANotifierOrAWorkingSeam`
     - beam deferral: `TestEnsure_MovesTheHubsBeamSettingsIntoThePrime`
     - worktree skip: `TestEnsure_ConcurrentWalks…`
   - The walk side of `carrySkipped` is no longer pinned alone. → Finding F2.
8. **The account letter list is committed before the rename to a letter.** Pinned by tier1 `TestEnsure_RenamesLegacyAccountValuesToListedLetters`, which also covers `missingAccountLetters`. → Finding F3 (redundant test).
9. **A failed reinterpretation rewrite writes no marker.** Pinned by the `AFailedRewriteWritesNoMarker` row in `reinterpret_test.go:665`. The tier1 `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` covers the restore after a failed board write.
10. **A current stamp skips the walk, and a repo default deleted after the stamp forces a walk.** Pinned by `stamp_test.go:53`.
11. **A hub-wide commit left unpushed is pushed by the next walk.** Pinned by the sync-count assertion in `TestEnsure_StaleWalk` (`ensure_integration_test.go:630`).
12. **An unpushed hub-wide config commit is replayed over an upstream that moved, or left unstamped when the upstream changed the same file.** No test pins this. → Finding F4.

**Findings**

- **F1 — MEDIUM, design. `internal/hubreconcile/beamdefaults.go:50-65`.** Nothing pins that a mid-merge prime gets no beam move commit and keeps both files' bytes.
  - The diff removed the tier1 `MidMerge` row (`ensure_integration_test.go`, old lines 333-338 in the diff piece). Only the pure `primeTakesBeamMove` row is left.
  - If the shell stopped reading `f.MergeBlocked()`, or the `if !midMerge` guard broke, no test would fail. The walk would then try a commit into a prime that is mid-merge.
  - Fix: put the `MidMerge` row back in `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove`. It costs one hub copy in a table that already makes them.
- **F2 — MEDIUM, design. `internal/hubreconcile/walk.go:154-155`.** No test fails if a failed run_settings carry stops keeping the stamp stale in the walk.
  - The diff removed `EnsureFailingRunSettingsCarry` and its walk (`export_test.go`; old `ensure_integration_test.go:247-254`).
  - `TestWalkOutcome` pins only the method, and `carry_test` pins only the return value of `carryMovedRunSettings`.
  - In the account test, the stamp also stays absent because the prime's worktree is held, so that test does not isolate the carry.
  - If this breaks, the stamp is written while board entries keep run_settings that every later seed refuses.
- **F3 — LOW, design. `internal/hubreconcile/decide_test.go:486`.** `TestMissingAccountLetters_ListsTheRenamedLettersTheListLacks` is a test of a loop helper that a broad test already covers.
  - The covering test is tier1 `TestEnsure_RenamesLegacyAccountValuesToListedLetters`. It asserts that the list widens to `[A, B, C]` before the prime's commit (`accountletters_integration_test.go`, the assertion near diff line 94).
  - Fix: drop the narrow test, or keep it as the decision's tier0 table only if the decision record's "decisions as tier0 rows" is taken to require it.
- **F4 — MEDIUM, design. Removed `TestEnsure_UnpushedHubWideCommit` (old `ensure_integration_test.go:433-486`).** Losing an unpushed hub-wide config commit is data loss, and no remaining test catches it.
  - The removed test pinned two cases: the unpushed commit is replayed over an upstream that moved on other paths and the build is stamped; and over an upstream that changed the same file, the walk lands nothing and leaves the stamp absent.
  - The change description says this is Bolt's own behaviour. The Bolt replay tests found are board-entry and records-push cases only: `boltreplay_integration_test.go:246-550` and `pushreplay_integration_test.go:43-423`. None replays a `_lym/config` commit or skips on a same-file conflict.
  - Fix: name the test that covers it, or keep one subtest of the removed test.
- **F5 — NIT, design. `internal/hubreconcile/decide_test.go`, `TestPlanBeamMove` row `RefusedAloneStays`.** The row repeats what `beamdefaults_test.go:223` already pins through the early return of `moveBeamDefaultsToPrime`: only refused settings, one line reported, nothing deferred. Drop the row.

**Tool calls**
1. `grep` of the subtest names in `internal/boardengine/pushreplay_integration_test.go`, and a search for config-file replay tests in the boardengine replay and fabricengine tests. The manifest held only the subtest names of `boltreplay_integration_test.go`, so I needed this to judge whether F4's coverage exists elsewhere.

I created no throwaway repositories.
