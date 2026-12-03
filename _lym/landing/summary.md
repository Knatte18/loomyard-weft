# hubreconcile: broad flow tests in place of narrow ones

Most tier-1 tests in `internal/hubreconcile` copied a hub of their own and walked it,
and some ran alone because they swapped process-wide state.
This change cuts test time: compatible fixtures share one walk, shared test state is installed once in `TestMain`,
and the failure message's cases become tier-0 rows.
Production code is unchanged, and so is `internal/farmlisten`.

## What changed

- **One stale-hub walk.**
  `TestEnsure_StaleWalk` arranges a stale hub holding many kinds of change and carries them in one walk.
  On the same hub, a second walk changes nothing, a current stamp skips the walk and a pair call reconciles only its pair.
  A walk that then fails in the pair names the file and leaves the pair's tree as it was,
  and after a repair the next walk stamps the build.
- **Other flows.**
  - `TestEnsure_SkipsAMidMergeWorktreeAndRetries`: concurrent calls, heddle's rendered files,
    and a fabric merge record on the pair beside a foreign `MERGE_HEAD` on the prime.
  - `TestEnsure_WalksPairsThatComeAndGo`: a pair registered during the walk, an unwired pair and a removed pair.
  - `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`: the restore after a failed board write,
    a failed and then a successful run_settings carry, and an overview that is current or whose heddle store does not load.
  - `TestEnsure_MovesTheHubsBeamSettingsIntoThePrime`: a moved setting, a dropped one,
    the wait for the prime's upstream and a later walk with nothing to move.
  - `TestEnsure_UnpushedHubWideCommit` holds both unpushed-commit cases as subtests.
- **Reinterpretation cases** are now fixtures of these flows and of the cross-module and account-letter flows,
  and `reinterpret_integration_test.go` is deleted.
- **Process-wide state.**
  `TestMain` installs heddle's worktree seam and the test-only slack reinterpretation for the whole binary.
  Every copied hub's board already tracks that reinterpretation's marker,
  so a test that wants it applied calls `unmarkReinterpretation` first.
  `TestEnsure_WithoutANotifierOrAWorkingSeam` is the tier-1 test that still runs alone,
  since it swaps out the worktree seam and the orch notifier.
- **Tier 0.**
  `TestWorktreeError_NamesTheFileAndTheWayForward` holds a row for each form of the failure message.
  `TestEnsure_HeldLockTimesOutWithoutStamping` also checks EnsureOrWarn's warning, and no longer runs in parallel.

## Timing

The median `internal/hubreconcile` tier-1 package time, over three runs on the local machine on each side,
fell from 32.9 s at the merge base to 18.9 s at `aaa70aa3d`.
Later commits on this branch add checks to the flows and were not timed.
`internal/farmlisten` measured a median of 3.0 s at the merge base.
Its tests are already a few broad flows and tier-0 tests.

## Checks removed or narrowed

- A pair marked by a foreign `MERGE_HEAD` is no longer walked.
- A stale heddle overview is no longer checked, neither its restore after a failed board write
  nor its re-render and commit by a successful walk.
- Real failing walks over an unreadable pair config, a broken board config
  and a template base that is not a YAML mapping are removed.
  Tier-0 rows check forms of the failure message instead.
- EnsureOrWarn's warning over a broken pair config, and the warning-free, stamping call after its repair,
  are no longer checked.
- The divergence warning for an unpushed hub-wide commit, naming the file and the sync command, is no longer checked.
  That the walk commits nothing and writes no stamp is still checked.
- After the heddle overview walks and some reinterpretation walks,
  the whole-board clean check is narrowed to the board's config dir.
- Reinterpretation mail counts cover only the lines holding that reinterpretation's text, not every mailed line.

## Design decisions

- The cases where the prime cannot take a beam move stay table rows over hubs of their own, since each needs its own walk.
  The refused beam value likewise stays a separate test.

## To check by hand

- Confirm that "Checks removed or narrowed" covers every assertion removed or loosened against the merge base,
  including around `TestEnsure_WithoutANotifierOrAWorkingSeam` in `internal/hubreconcile/ensure_integration_test.go`,
  and that each loss is acceptable.
- Time `internal/hubreconcile` at the branch head, which the figures above do not cover.
- The per-package test time budget exemptions for `internal/hubreconcile` and `internal/farmlisten`
  are not changed by this diff.
  Both medians above are under the 60 s default, so both exemptions are candidates for removal.

## Merge danger

**Door:** two-way
**Blast radius:** hubreconcile
