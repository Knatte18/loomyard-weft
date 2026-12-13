```yaml
lens: row-validity
outcome: reported
```

Task: review the plan's test rows through the row-validity lens.

1. BLOCKING. Card 5 (handler log line) and Card 10, row 1 and the figure's log-count assertion. Card 5 writes the per-operation line with `logger.Info`, but `runDaemon` sets `logger.SetVerbosity(0)`. At 0, `levelVar` is `slog.LevelWarn`. So no Info line reaches `daemon.log`: D7's one log line per operation is never written, and Card 10's assertions on the log fail.
   Evidence: `internal/logger/logger.go:362-365` (count <= 0 sets LevelWarn); `internal/creelcli#runDaemon` calls `logger.SetVerbosity(0)`.
   Fix: log at Warn, or through a sink the daemon log keeps at verbosity 0.

2. MEDIUM. Card 7 (`TestRun_RunsTheHooksAndForwardsOrPasses`) and Card 6 (`TestRead`) need a `TestMain` that neither card creates.
   - `internal/gitshim` is a new test package whose tier1 test spawns git through gitkit. `TestHermeticGitEnv_GitSpawningPackagesHaveTestMain` requires such a package to run under `gitkit.HermeticGitEnv()` via a TestMain, or to be allowlisted.
   - The pass-through row re-executes the test binary as the shim. That also needs TestMain dispatch (as gitexec's `testmain_test.go` does for tenter).
   - No card creates `internal/gitshim/testmain_test.go`, and no card lists `cmd/lym#TestHermeticGitEnv_GitSpawningPackagesHaveTestMain`.
   - Evidence: `cmd/lym/hermeticenv_test.go:1-6,88`. Card 7 lists no TestMain under Create.

3. MEDIUM. Card 7, pass-through rows. `Run`'s Pass path is `syscall.Exec`. Any row whose argv passes would replace the test process if driven in-process. The card routes only the `rev-parse` row through a child, but it gives `Run` no exec seam and states no rule that in-process rows must never reach Pass.
   Evidence: Card 7 Intent, "Pass: `syscall.Exec` of the real git".

4. MEDIUM. Card 4, `TestGitStage_RefusesEveryFormOverAnEmbeddedRepository`.
   - (a) The marker can be written by the fact read itself. `ReadHostGitFacts` reads `Unmerged` through `ConflictedFiles`, which is `git diff --name-only --diff-filter=U`. That compares the index with the worktree, the read the record says ran the tracked gitlink's clean filter for `status`. The row could fail on correct code, or the card must state that a stage reads no `Unmerged` (the soft rule needs it only for a reset). Evidence: `internal/gitrepo/merge.go:157-158`; Card 3, facts bullet `Unmerged`.
   - (b) The test runs in `strandbroker_test`, which has no hub or pair fixture. The card names "a hub worktree with a slug" but lists no hubforge or gitkit helper under Uses or Create. Evidence: `strandbroker_test` holds only `client_test.go`, `decide_test.go` and `testmain_test.go`.

5. MEDIUM. Card 4, the same test's commit row. "`commit -a`'s update-mode stage" over an untracked embedded repository is refused by the `Embedded` fact, which walks the whole tree for `Update`. The row therefore cannot tell the update-mode stage's own reach from the walk's. Its "marker absent" also holds trivially whenever `Decide` refuses before any run. Of these rows, only the tracked-gitlink one can fail if the `Embedded` fact is wrong for paths. Evidence: Card 3, `embeddedRepositories` walking the whole tree for `All`, `Update` or no pathspec.

6. LOW. Card 3 rows repeat tent-git-host-runs Card 7's tests. "Remote-refs lock held makes the reset refuse" and "with index replaced by a symlink the stage refuses" duplicate rows that `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` already holds through the same `ResetMoving` and `Stage`. Evidence: ahead `07-fabricengine-host-git-verbs.md` Test paragraph ("refuses while the test holds the remote-refs lock", "an `index` replaced by a symlink refuses").

7. LOW. Card 9's seams versus Card 8's fill. Card 9 seams `gitShimDir` in `tenterSeams`, but `forAgent`'s `EnsureGitShimDir(tenterPath)` (Card 8) is unseamed. A line test whose policy declares `git_shim_dir` would render `--set git_shim_dir=` from the real state directory beside a PATH from the seam. Today's fixtures declare no `git_shim_dir`, so it does not bite now, but the card does not say which value wins. Evidence: `internal/shuttleengine/tenter_test.go:84,914` (fixtures without `git_shim_dir`).

8. LOW. Card 5, `TestDaemon_Lifecycle` subtest. The row's `brokerCall` closure hard-codes `creelengine.VerbBrokerStart` (`server_test.go:1449` per exploration). The new git subtest needs the closure to take the verb, a change the card does not state.

Tool calls:
- Grep of `TestForAgent`, `tenter_test` policy fixtures and package clauses: my context lacked the fixtures' placeholder sets.
- Read of `ConflictedFiles`, `logger.SetVerbosity`, the `Fabric.Merge*` methods and the TestMain enforcement files: my context lacked their bodies.
- Read of the `hermeticenv_test.go` header: my context lacked the hermetic-package rule.
