# hubreconcile: walk decisions as table rows, real-hub walks cut 36 to 23

`internal/hubreconcile`'s tests spent their time on real-hub walks: 36 `Ensure` calls over 16 hub copies.
This change moves the walk's decisions that need no I/O into code of their own, tests them as table rows with no process or git,
and keeps as real-hub walk tests (the `_integration_test.go` files) only what a real hub and git show.
It follows the rewrite that `internal/fabricengine` had, as `docs/research/speed/test-time-remeasure-2026-12-06/report.md` ranks it.

## What changed

- **`decide.go`** (new, production) holds the decisions the walk makes from what it read:
  - `walkOutcome`: which skipped or held-back step leaves the build stamp stale, whether the run_settings carry runs, and whether the once-per-machine carries run;
  - `classifyCommitFailure`: a failed worktree commit keeps a landed commit, restores and skips when a merge began, or restores and fails;
  - `missingAccountLetters`: the renamed letters the hub's account letter list lacks;
  - `primeTakesBeamMove` and `planBeamMove`: whether the prime takes the hub's beam settings now, which settings leave the board's `beam.yaml`, which wait for the prime's upstream, and which lines the notice reports.

  `walk.go`, `beamdefaults.go` and `accountletters.go` call them in place of their inline branches.
  Behaviour is unchanged in effect, but for these differences in `beamdefaults.go`:
  - the prime's mid-merge and uncommitted-`beam.yaml` holds now log one message, with the fields `worktree`, `mid_merge` and `way_forward`, and `uncommitted` only when that state was read;
  - a mid-merge prime no longer has `RecordsFileUncommitted` called on it, one git call fewer;
  - `moveLines` no longer filters by `Reported()`, since `planBeamMove` selects the reported settings.
- The `afterRunSettingsCarrySave` test hook and `EnsureFailingRunSettingsCarry` stay, so a tier1 walk still shows a failed carry leaving the stamp stale.
- **New tests that need no process or git:**
  - a table per decision above (`decide_test.go`);
  - a temp-dir test of the config snapshot and both restores, covering a cross-module file, a marker, a stray file and another process's write (`snapshot_test.go`);
  - a table over `applyReinterpretations`: rewrite, flag, leave alone, already marked, absent file, `RunsWithoutFile` and a failed rewrite (`reinterpret_test.go`);
  - a refused board beam value that never opens the prime (`beamdefaults_test.go`).
  
  The held-lock test becomes a table over the stamp: no stamp, another build's stamp and a deleted repo default wait for the lock and time out, and the running build's stamp returns at once.
- **Real-hub walk tests cut** to what needs a real hub:
  - `TestEnsure_StaleWalk` drops its current-stamp walk (now a table row) and its repair walk, and checks that the second walk asks for the board's sync again.
  - The mid-merge test, renamed `TestEnsure_ConcurrentWalksCommitOnceAndSkipAMidMergeWorktree`, drops the retry walk after the merge clears.
  - `TestEnsure_WalksPairsThatComeAndGo` walks the unwired pair and the removed pair in one walk.
  - `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` keeps the failed-carry walk and drops the current-overview walk and the broken-heddle walk. The broken heddle store moves into `TestEnsure_MovesKeysAcrossModules`.
  - `TestEnsure_MovesKeysAcrossModules` keeps its second walk and drops its failed walk. The restore of cross-module files is in the snapshot test.
  - `TestEnsure_MovesTheHubsBeamSettingsIntoThePrime` drops its third walk. `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove` keeps its mid-merge row, which also has a `primeTakesBeamMove` row.
  - `TestEnsure_RenamesLegacyAccountValuesToListedLetters` drops its unreachable-remote walk and its pair call.
  - `TestEnsure_WithoutANotifierOrAWorkingSeam` is one walk with the board remote unreachable. It also moves a pair key, so the missing notifier is exercised and logged.
  - `TestEnsure_KeepsARefusedBeamValueInTheBoardAndStamps` is removed.
  - `TestEnsure_UnpushedHubWideCommit` stays without its rerun walk, which the stale walk's second walk covers.
- `docs/research/speed/test-time-remeasure-2026-12-06/report.md` and its index entry in `docs/research/README.md` record the outcome.

## Design decisions

- Decisions stay in `internal/hubreconcile`, in `decide.go`, rather than in a new package.
  They are few and private to the walk, and the package's import allowlist stays as it is.
- Temp-dir tests that do file I/O without spawning a process stay among the no-process tests, since the module owns that state.
  These are the snapshot, reinterpretation, refused-beam and stamp tests.
- `TestEnsure_UnpushedHubWideCommit` stays, since no other test replays an unpushed hub-wide config commit over a moved upstream.
  Its rerun walk goes: every write asks for the board's sync, which the stale walk's second walk shows.
- The broad test of a failed pair commit beside an operator's override stays a real-hub walk test.
  It guards against data loss, and it costs one pair call.
- The real-hub `UntrackedFile` row stays: no test elsewhere covers an untracked prime `beam.yaml` being treated as uncommitted.
- Two assertions are loosened to drop the walks that checked them:
  - `TestEnsure_WithoutANotifierOrAWorkingSeam` no longer ends on a written stamp after the walk with a refusing worktree seam; the second walk over a removed remote is gone.
  - `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` no longer checks that a current heddle overview stays out of the walk's board commit; two extra walks are gone.

## Measurements

Package test time is go's `ok` line for `./internal/hubreconcile`, run with `-count=1 -v` on one machine.
The 1-minute load average is for a 12-thread machine that other runs were sharing.
`8f3fa1cc0` holds the same code as the change's last commit; only the two research documents differ after it.
"Walk tests" are the package's `_integration_test.go` files, which walk a real hub with git; "decision tests" are the rest.

| Side | Commit | Tests | Run 1 | Run 2 | Load at start |
|---|---|---|---|---|---|
| Before | `12bd72102` | walk tests | 15.93 s | 23.41 s | about 17 |
| After | `8f3fa1cc0` | walk tests | 8.09 s | 28.15 s | 17.9, 15.8 |
| Before | `12bd72102` | decision tests | 0.30 s | 1.08 s | about 17 |
| After | `8f3fa1cc0` | decision tests | 0.33 s | 0.44 s | 20.1, 20.1 |

| Count | Before | After |
|---|---|---|
| `func Test` lines in the package's test files | 23 | 30 |
| Calls to `hubforge` and `gitkit` functions, `HermeticGitEnv` apart | 114 | 104 |
| `Ensure` calls in the walk test files | 36 | 23 |

## To check by hand

- The walk tests' target of 5 s is not met, and the figures show no firm cut.
  The after side ran at a load as high as the before side's, and the two sides' ranges overlap.
  The serial `TestEnsure_WithoutANotifierOrAWorkingSeam` may hold up the parallel tests while it builds the shared hub template;
  this is a guess, not measured here.
  Re-run `go test -count=1 -v ./internal/hubreconcile` on an idle machine, before and after the change, to judge the cut.

## Merge danger

**Door:** two-way
**Blast radius:** hubreconcile
