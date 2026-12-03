# hubreconcile: broad flow tests in place of narrow ones

`internal/hubreconcile` and `internal/farmlisten` are both exempt from the per-package test time budget.
In `internal/hubreconcile`, nearly every tier-1 test copied a hub of its own and walked it, often for one assertion.
Five of those tests ran alone, one after another, because they swapped process-wide state.
This change makes compatible fixtures share one walk, moves process-wide test state into `TestMain`, and moves message rules into tier-0 rows.
Production code is unchanged.

## What changed

- **Shared walks.**
  `TestEnsure_StaleWalk` arranges one stale hub that holds every kind of change a walk carries:
  keys a newer binary wrote, a deleted repo default, old keys in the board's, the prime's and the pair's files,
  renamed beam values in tracked and local files, a value the test-only reinterpretation rewrites, and a seed-only file behind its template.
  One walk carries all of them.
  On the same hub, a second walk changes nothing, a current stamp skips the walk and a pair call reconciles only its pair.
  A walk that fails in the pair then names the file and leaves the tree as it was, and a repair lets the next walk stamp the build.
  This replaces nine tests and three of the reinterpretation cases.
- **Flows of their own.**
  - `TestEnsure_SkipsAMidMergeWorktreeAndRetries` runs the concurrent-call check, the rendering of heddle's file targets,
    and both mid-merge markers in one walk, one on each worktree.
  - `TestEnsure_WalksPairsThatComeAndGo` covers a pair registered during the walk, an unwired pair and a removed pair.
  - `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` covers the restore after a failed board write:
    the reinterpretation's marker, a template base, the heddle overview and a moved beam setting.
    It then covers a failed run_settings carry, the carry that follows,
    and an overview that is current or whose heddle store does not load.
  - `TestEnsure_MovesTheHubsBeamSettingsIntoThePrime` covers a moved setting, a dropped setting,
    the wait for the prime's upstream and a later walk with nothing to move.
  - The two unpushed hub-wide commit cases are subtests of `TestEnsure_UnpushedHubWideCommit`.
  - The reinterpretation's remaining cases became fixtures of existing flows:
    a value it leaves alone in the cross-module flow, a flagged value with a notifier error in the account-letter flow,
    and a flagged value whose mail is not posted in the beam flow.
- **Process-wide state set once.**
  `TestMain` installs heddle's worktree seam and the test-only slack reinterpretation for the whole binary.
  The walk that wires each hub template runs in the test process, so every copied board already tracks the reinterpretation's marker.
  A test that wants the reinterpretation applied drops the marker from its board first, through `unmarkReinterpretation`.
  `TestEnsure_WithoutANotifierOrAWorkingSeam` is the one tier-1 test left that runs alone.
  It swaps out the notifier and the seam for a walk over an unreachable board remote, then for a walk that ends done.
- **Rules at tier 0.**
  `TestWorktreeError_NamesTheFileAndTheWayForward` holds rows for each form of the failure message:
  no file, a worktree file, a board file naming the default-layer command, and a template base naming no command.
  `TestEnsureOrWarn_WarnsWithTheWayForward` checks the warning over a held lock.

Top-level tests at tier 1 fell from 26 to 11, and those at tier 0 rose from 9 to 11.
The test results a tier-1 run reports fell from 71 to 41, and hub copies from 46 to 15.

## Measurements

Each run was `lym gate test --host local --tier 1 --no-carry <package> -- -count=1` on one machine;
the figure is the package time on go's `ok` line.

| Package | Side | Runs | Median | Load average at the runs |
|---|---|---|---|---|
| `internal/hubreconcile` | Before, `39bd3bee8` | 40.5 s, 32.9 s, 29.9 s | 32.9 s | 19 to 27 |
| `internal/hubreconcile` | After, `aaa70aa3d` | 18.9 s, 10.5 s, 20.5 s | 18.9 s | 22 to 30 |
| `internal/farmlisten` | Before, `39bd3bee8` | 3.0 s, 2.9 s, 4.4 s | 3.0 s | 18 to 25 |

Both packages run well within the default budget of 60 s.

## Behaviours the deleted tests pinned that nothing still reaches

- A stale heddle overview restored after a failed board write and committed after; the missing overview takes that path now.
- As real walks: an unreadable pair config, a broken board config, and a template base that is not a YAML mapping.
  Their messages are now tier-0 rows, and the board's restore after a failed write is reached through the hooked failure.
- EnsureOrWarn's warning over a broken config, and the warning-free call after its repair.
- The log lines of an unreachable board remote (`fetch_failed`) and of an unpushed commit that diverged from its upstream.
  Their outcomes, no commit and no stamp, are still checked.
- A pair's foreign `MERGE_HEAD` and a prime's fabric merge record.
  The flow marks the pair with a merge record and the prime with a `MERGE_HEAD`.

## Design decisions

- `internal/farmlisten` is unchanged.
  Its tests are already a few broad flows, over a socket, a farm server and a moved listener, plus in-process tier-0 rows,
  and its tier-1 time is about 3 s, all of it the one test that builds and runs the farm server.
- The beam cases a prime cannot take stay a table of four rows over hubs of their own.
  Each needs its own walk, and a hub copy costs a fraction of a second, so a serial flow would only lengthen the package's wall time.
  The refused beam value stays a test of its own:
  a refused value is reported only on a walk where no setting waits, for a key the prime leaves unset.
- The `package_budget_exempt` rows of both packages are not changed here; the measurements above recommend removing both.
- A concurrent change adds `TestEnsure_FailedPairCommitKeepsAConfigFileWrittenBesideTheWalk` to `ensure_integration_test.go`.
  It uses only helpers this file keeps, so a merge keeps it as a test of its own.

## Merge danger

**Door:** two-way
**Blast radius:** hubreconcile
