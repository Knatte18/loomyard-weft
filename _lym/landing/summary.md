# hubreconcile: walk decisions tested as tier0 rows, tier1 walks halved

`internal/hubreconcile`'s tests spent their time on real-hub walks: 36 `Ensure` calls over 16 hub copies at tier1.
This change moves the walk's decisions that need no I/O into code of their own, tests them as table rows at tier0,
and keeps at tier1 only what a real hub and git show.

## What changed

- **`decide.go`** (new, production) holds the decisions the walk makes from what it read:
  - `walkOutcome`: which skipped or held-back step leaves the build stamp stale, whether the run_settings carry runs, and whether the once-per-machine carries run;
  - `classifyCommitFailure`: a failed worktree commit keeps a landed commit, restores and skips when a merge began, or restores and fails;
  - `missingAccountLetters`: the renamed letters the hub's account letter list lacks;
  - `primeTakesBeamMove` and `planBeamMove`: whether the prime takes the hub's beam settings now, which settings leave the board's `beam.yaml`, which wait for the prime's upstream, and which lines the notice reports.
  `walk.go`, `beamdefaults.go` and `accountletters.go` call them in place of their inline branches.
  Behaviour is unchanged, but for one log line: the prime's mid-merge and uncommitted-`beam.yaml` holds now log one message that names both facts.
- The `afterRunSettingsCarrySave` test hook and `EnsureFailingRunSettingsCarry` are gone; `carryMovedRunSettings` takes no hooks.
- **New tier0 tests:** a table per decision above (`decide_test.go`),
  a temp-dir test of the config snapshot and both restores, covering a cross-module file, a marker, a stray file and another process's write (`snapshot_test.go`),
  a table over `applyReinterpretations`: rewrite, flag, leave alone, already marked, absent file, `RunsWithoutFile` and a failed rewrite (`reinterpret_test.go`),
  and a refused board beam value that never opens the prime (`beamdefaults_test.go`).
  The held-lock test becomes a table over the stamp: no stamp, another build's stamp and a deleted repo default wait for the lock and time out, and the running build's stamp returns at once.
- **Tier1 flows cut** to what needs a real hub:
  - `TestEnsure_StaleWalk` drops its current-stamp walk (now a tier0 row) and its repair walk, and checks that the second walk asks for the board's sync again.
  - The mid-merge test, renamed `TestEnsure_ConcurrentWalksCommitOnceAndSkipAMidMergeWorktree`, drops the retry walk after the merge clears.
  - `TestEnsure_WalksPairsThatComeAndGo` walks the unwired pair and the removed pair in one walk.
  - `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` drops the failed-carry walk (the carry's failure and the stale stamp are tier0 rows), the current-overview walk and the broken-heddle walk. The broken heddle store moves into `TestEnsure_MovesKeysAcrossModules`.
  - `TestEnsure_MovesKeysAcrossModules` drops its second walk and its failed walk. The restore of cross-module files is in the snapshot test.
  - `TestEnsure_MovesTheHubsBeamSettingsIntoThePrime` drops its third walk. `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove` drops its mid-merge row, which is now a `primeTakesBeamMove` row.
  - `TestEnsure_RenamesLegacyAccountValuesToListedLetters` drops its unreachable-remote walk and its pair call.
  - `TestEnsure_WithoutANotifierOrAWorkingSeam` is one walk with the board remote unreachable. It also moves a pair key, so the missing notifier is exercised and logged.
  - `TestEnsure_KeepsARefusedBeamValueInTheBoardAndStamps` and `TestEnsure_UnpushedHubWideCommit` are removed.
- `docs/research/speed/test-time-remeasure-2026-12-06/report.md` and its index entry record the outcome.

## Design decisions

- Decisions stay in `internal/hubreconcile`, in `decide.go`, rather than in a new package.
  They are few and private to the walk, and the package's import allowlist stays as it is.
- Temp-dir tests that do I/O without spawning a process stay at tier0, as the test-speed rule allows for a module's own state.
  These are the snapshot, reinterpretation, refused-beam and stamp tests.
- `TestEnsure_UnpushedHubWideCommit` is dropped. Its replay of an unpushed commit over a moved upstream is the Bolt write's own behaviour.
  What the walk adds is covered elsewhere: a skipped board write leaves the stamp stale (the unreachable-remote walk and a `walkOutcome` row), and every write asks for the board's sync (the stale walk's second walk).
- The broad test of a failed pair commit beside an operator's override stays at tier1.
  It guards against data loss, and it costs one pair call.
- The tier1 `UntrackedFile` row stays: no test elsewhere covers an untracked prime `beam.yaml` being treated as uncommitted.

## Measurements

Package test time is go's `ok` line for `./internal/hubreconcile`, run with `-count=1 -v` on the local host.
The 1-minute load average is for a 12-thread machine that other runs were sharing.

| Side | Commit | Tier | Run 1 | Run 2 | Load at start |
|---|---|---|---|---|---|
| Before | `12bd72102` | tier1 | 15.93 s | 23.41 s | about 17 |
| After | `a3876199d` | tier1 | 11.73 s | 6.54 s | 25.5, 29.2 |
| Before | `12bd72102` | tier0 | 0.30 s | 1.08 s | about 17 |
| After | `a3876199d` | tier0 | 0.29 s | 0.28 s | 28.7 |

| Count | Before | After |
|---|---|---|
| `func Test` lines in the package's test files | 23 | 29 |
| Calls to `hubforge` and `gitkit` functions, `HermeticGitEnv` apart | 114 | 97 |
| `Ensure` calls in the tier1 test files | 36 | 18 |
| Slowest tier1 test | 14.3 s, 15.7 s | 6.4 s, 5.6 s |

- The after side ran at a higher load than the before side, and the two sides' ranges overlap, so the times do not show a firm cut.
  The first after run spent about 5 s in the serial `TestEnsure_WithoutANotifierOrAWorkingSeam`, which builds the shared hub template. Every parallel test waits behind it.
- The 5 s target was not met in either after run.
  The floor is the serial template build plus the longest parallel flow, `TestEnsure_StaleWalk`, at 5.6 to 6.4 s.

## Merge danger

**Door:** two-way
**Blast radius:** hubreconcile
