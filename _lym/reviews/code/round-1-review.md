---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/hubreconcile/ensure_integration_test.go#TestEnsure_WithoutANotifierOrAWorkingSeam
    summary: Assertions of tests at the review base are removed with no equally strict holder and no Loosened-Check trailer on any commit of the range
    fix: "Two changes. (1) Restore the one removed check a non-parallel flow can still hold: in TestEnsure_WithoutANotifierOrAWorkingSeam (package hubreconcile_test, which already runs alone), add `logs := logcapture.Capture(t)` before the first Ensure (re-adding the import github.com/Knatte18/loomyard/internal/testkit/logcapture) and, after the walk with the unreachable remote, fail unless logs.String() holds \"fetch_failed\", as the deleted TestEnsure_UnreachableBoardRemoteSkipsHubWideConfigAndLeavesStampAbsent did. (2) For every other removed check, add a commit to the range whose message carries one `Loosened-Check:` trailer per check, naming it and the measured cause (the package's tier-1 median fell from 32.9 s to 18.9 s under `lym gate test --host local --tier 1`, as the change description's table records). The checks to name: the divergence warning naming the hub-wide file and `lym board sync` (old TestEnsure_UnpushedHubWideCommitOverAnUpstreamThatChangedTheSameFileLeavesStampAbsent); EnsureOrWarn's warning naming a broken pair config, and the warning-free, stamping call after its repair (old TestEnsureOrWarn_WarnsWithTheWayForward row one); the real failing walks over an unreadable pair config, a broken board config and a template base that is no YAML mapping, each checking the message through Ensure, the file kept, the repo's status unchanged and, where repaired, the stamp (old TestEnsure_FailedWalkNamesTheFileAndLeavesTheTreeAsItWas rows two to four); the stale overview restored to its prior content (old heddle-overview row); and the whole-board porcelain status after the overview walks, narrowed to assertConfigDirClean. Unverified: that the restored fetch_failed assertion fails once the warning is dropped."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/ensure_integration_test.go#TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater
    summary: The current-overview and broken-heddle-store steps pass even when the walk lands no commit, because the fixture commit deleteBoardLoomDefault makes already names the loom default and not the overview
    fix: "In each of the two steps after the carry, read `head := gitkit.RevParse(t, board, \"HEAD\")` right after deleteBoardLoomDefault, and after the walk fail unless the board tracks loomDefaultRel again (slices.Contains(gitkit.LsFiles(t, board), filepath.ToSlash(loomDefaultRel))) and the newest non-event commit differs from head. Keep the existing lastWriteCommitFiles checks. Unverified: that the added check fails once the walk is skipped."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/hubreconcile/errors_test.go#TestEnsureOrWarn_WarnsWithTheWayForward
    summary: A narrow tier-0 test whose held-lock fixture duplicates TestEnsure_HeldLockTimesOutWithoutStamping in stamp_test.go
    fix: "Merge the warning check into TestEnsure_HeldLockTimesOutWithoutStamping (internal/hubreconcile/stamp_test.go, package hubreconcile): after its Ensure and stamp checks, capture logs with logcapture.Capture(t), call EnsureOrWarn(geom, Options{LockWait: 50 * time.Millisecond}) and fail unless the log holds geom.LockPath(), \"re-run this verb once the reconcile can finish, or run a start verb to retry it\" and \"`lym beam start`\". Drop that test's t.Parallel with a comment that the logger's output is process-global. Delete TestEnsureOrWarn_WarnsWithTheWayForward from errors_test.go, with its now unused imports (os, path/filepath, time, lock, logcapture), and drop the warning from that file's header comment."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:81
    summary: The change description names other work, a concurrent change that adds a test this diff does not hold
    fix: "Delete the last bullet of `## Design decisions` in _lym/landing/summary.md, the one opening \"A concurrent change adds TestEnsure_FailedPairCommitKeepsAConfigFileWrittenBesideTheWalk\", together with its second line."
---

### [MEDIUM] Removed assertions with no holder and no Loosened-Check trailer

**Location:** `internal/hubreconcile/ensure_integration_test.go#TestEnsure_WithoutANotifierOrAWorkingSeam`

**Issue:** The merge into broad flows drops several assertions that the review base's tests held, and no test in the diff holds them as strictly.
The change description lists most of them under "Behaviours the deleted tests pinned that nothing still reaches", but no commit in `39bd3bee8..HEAD` carries a `Loosened-Check:` trailer.
The rubric counts each such removal as a finding.

Some of these behaviours are still held through a sibling path, and those need no restore:
- the pair restore, reached by the unparseable pair config in `TestEnsure_StaleWalk`;
- the board restore, reached by the hooked failure in `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`;
- the prior-content restore, shown by `slack.yaml` returning from 600 to 10.

So none of the removals leaves data integrity unguarded, and the finding stays MEDIUM.
The `fetch_failed` warning can be checked again at no cost, since `TestEnsure_WithoutANotifierOrAWorkingSeam` already runs alone.

### [LOW] Overview steps pass without a walk commit

**Location:** `internal/hubreconcile/ensure_integration_test.go#TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`

**Issue:** `deleteBoardLoomDefault` (`ensure_integration_test.go:249-254`) commits the deletion of `loomDefaultRel`.
When the walk lands no commit, `lastWriteCommitFiles` returns that fixture commit, which names the loom default and not the overview, so both steps' checks pass.
The test's doc comment says a walk whose heddle store does not load "still commits", and nothing checks that.
The deleted rows had the same weakness, but this flow now walks a stamped hub, so it depends on the deletion making the stamp stale.

### [LOW] EnsureOrWarn's tier-0 test duplicates the held-lock fixture

**Location:** `internal/hubreconcile/errors_test.go#TestEnsureOrWarn_WarnsWithTheWayForward`

**Issue:** `stamp_test.go`'s `TestEnsure_HeldLockTimesOutWithoutStamping` already builds the same fixture at tier 0: temp board and worktree dirs, a held write lock and a 50 ms `LockWait`.
The warning is one more assertion on that fixture, per PATTERN-test-speed's Test economy, which says a new test function must cover a behaviour no existing test covers or else become an assertion in one.

### [LOW] Change description names other work

**Location:** `_lym/landing/summary.md:81`

**Issue:** The `## Design decisions` bullet on a concurrent change that adds `TestEnsure_FailedPairCommitKeepsAConfigFileWrittenBesideTheWalk` describes another task's work.
That test is not in this diff.
The rubric's "Names of the tooling" bullet flags a change description that names another task.

## Rejected

- The unwired-pair step in `TestEnsure_WalksPairsThatComeAndGo` runs after a walk that has already reconciled `pair-a`. It is no looser than the deleted test, whose fresh stale hub also gave the pair no records commit (the old stale-build test asserted "records commits: want none"). Not a loosened check.
- The summary says a prime's fabric merge record is no longer reached, though the `MidMerge` row of `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove` marks one. That row checks the beam move, not the walk's worktree skip, and I did not show the two share a code path. Not established.
- Scope: `internal/farmlisten` is unchanged. Its tier-1 tests are already three broad parallel flows, and its corners are tier-0 tables, so the Goal's Wanted bullets ask nothing of its code. The budget row is the orch's to edit. No finding.

## Ground truths checked

- Production code is unchanged: every file the range touches is a `_test.go` file, and `worktreeErrorFor` and `boardErrorFor` exist at `internal/hubreconcile/walk.go:583,596`.
- Top-level tests went from 26 to 11 at tier 1 and from 9 to 11 at tier 0, counted at `39bd3bee8` and HEAD.
- The default budget of 60 s is `package_budget_sec: 60` in `internal/gateslot/template.yaml`.
- The only non-parallel tier-1 test is `TestEnsure_WithoutANotifierOrAWorkingSeam`.
- Process-wide state is safe:
  - `InstallReplay` runs once behind `sync.Once`.
  - The hubforge template is built once per binary, after `TestMain` installs the seam and the reinterpretation.
  - The swapped seam and notifier are restored through `t.Cleanup` in a test that runs alone.
- `TestWorktreeError_NamesTheFileAndTheWayForward` asserts literal strings, not values computed the way the code computes them.
- The `Door: two-way` call fits a test-only diff.
