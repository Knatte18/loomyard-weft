# Lens review

Every lens returned a report; each is saved beside this file as `lens-review.lens-<lens>.md`.

- row-validity, BLOCKING, the per-operation log line at Info never reaches `daemon.log` — fixed as proposed: card 5 logs it with `logger.Warn`, the doc comment naming `runDaemon`'s `SetVerbosity(0)` (`internal/logger/logger.go:362-365` confirmed).
- guard-reach, BLOCKING, a `:` magic pathspec passes the broker and the walk — fixed as proposed: card 4's new pure `checkGitRequest` refuses a pathspec opening `:` under `RuleGitPathspec`, with a `TestDecide` row.
- guard-reach, MEDIUM, `gitFacts` reads before `Decide` sees a malformed request — fixed as proposed: card 5's `Serve` runs `checkGitRequest` before it opens a `HostGit` or reads a fact; overview Shared Decision added.
- guard-reach, MEDIUM, a target that names no commit fails the fact read instead of refusing — fixed as proposed: card 3 reads the ancestry, floor and reflog facts only when `TargetIsCommit` holds.
- guard-reach, MEDIUM, `--git-dir`/`--work-tree` from outside the store pass untouched — fixed as proposed: card 6's `Repo` lookup takes a new `RepoAt` with those options and routes by the repository they name, with a `TestRead` row.
- guard-reach and way-forward, MEDIUM (merged), `forAgent` writes the shim directory from inside a tent for a code run — fixed as proposed: card 8 writes only outside a tent; inside one it fills the binary's existing directory or the shim root and creates nothing, with a row.
- coverage, MEDIUM, no test reaches the four rewired gitexec spawn sites — fixed as proposed: card 2 adds tier1 `TestRun_NeverStartsAShimDirectorysGit` with a recording `git` in a shim directory first on PATH.
- coverage, MEDIUM, the floor's merge-base fallback is never read from git — fixed as proposed: a row in card 3's tier1 test on a pair origin does not hold.
- coverage, MEDIUM, `git reset <commit>` with no mode is unspecified — fixed as proposed: card 6 reads it as `--mixed` and forwards it, with a row.
- row-validity, MEDIUM, `internal/gitshim` has no hermetic TestMain or shim dispatch — fixed as proposed: card 7 creates `TestMain` under `gitkit.HermeticGitEnv()` with a marker-argument dispatch to `Run` (`cmd/lym/hermeticenv_test.go:88` confirmed).
- row-validity, MEDIUM, in-process rows could reach `syscall.Exec` — fixed as proposed: card 7 adds the `execGit` package variable, swapped by the in-process rows.
- row-validity, MEDIUM, the strandbroker tier1 stage test's fact read can run the filter (`ConflictedFiles` diffs the worktree, `internal/gitrepo/merge.go:157` confirmed) — fixed as proposed: card 3 reads `Unmerged` for a `--soft` reset alone, through the new index-only `HasUnmergedEntries`.
- row-validity and forced-edits, MEDIUM/LOW (merged), the strandbroker tier1 test has no hub fixture, and its refuse-before-run rows pass trivially — fixed differently: the proposed fixture additions to `strandbroker_test` were not made, since the hub rig and the host-git approval live in `fabricengine_test`; the test is dropped from card 4, and card 3's tier1 test asserts per stage form that the facts name the repository or gitlink with the marker absent after the read, while `TestDecide` refuses those facts.
- way-forward, MEDIUM, the walk refuses `-u`/`-a` over nested repositories the add would never take — fixed differently: the proposed index-only reading for update mode was not made, since the acceptance criterion pins `-u` and `commit -a` over an untracked embedded repository as refusing; card 3's walk skips ignored directories (`IgnoredPaths`, `internal/gitrepo/treereads.go:458`), which no stage form takes, with a row.
- forced-edits, MEDIUM, the `TestForAgent` row needs `t.Setenv` in a parallel test (`internal/tenting/tenting_test.go:294` confirmed) — fixed as proposed: card 8's rows move to the non-parallel tier0 `TestForAgent_FillsTheGitShimDir`.
- coverage, LOW, `Unmerged` read runs a worktree diff before the embedded refusal — fixed as proposed, by the `HasUnmergedEntries` change above.
- coverage, LOW, hook order around `-a` and `prepare-commit-msg` under `--no-verify` unasserted — fixed as proposed: rows in card 7's test.
- coverage, LOW, the trusted reflog never shown under `StopReflogs` — fixed as proposed: card 3's test turns `StopReflogs` on.
- coverage, LOW, no test that a failed dial runs no real git — fixed as proposed: row in card 7's test.
- coverage, side note, shuttleengine line tests would write under the real state directory — disputed, premise false: no `internal/shuttleengine/*_test.go` reads `agentpolicy` (grep), and row-validity's evidence `internal/shuttleengine/tenter_test.go:84,914` shows their fixtures declare no `git_shim_dir`; card 9 now says so.
- row-validity, LOW, card 3 repeats the dependency's remote-refs-lock and index-symlink rows — fixed as proposed: both rows dropped, card 3 naming `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` as their holder.
- row-validity, LOW, card 9's seams versus card 8's fill — fixed as proposed: card 9 states the seams feed PATH and `LYM_GIT_SHIM_DIR` alone and the fixtures declare no `git_shim_dir`.
- row-validity, LOW, the `brokerCall` closure hard-codes `VerbBrokerStart` (`internal/creelengine/server_test.go:1449` confirmed) — fixed as proposed: card 5 states the closure takes the verb.
- guard-reach, LOW, `Client.Git`'s older-daemon error names an unreachable state (`brokercall.go:129-132`) — fixed as proposed: written as a fail-loud wiring guard.
- guard-reach, LOW, two guards for the prime site — disputed, every fix worse: card 3's fail-loud guard keeps `ReadHostGitFacts` safe for any later caller that skips the broker's prime rule, and removing it drops that protection while removing nothing a reader trips over.
- way-forward, LOW, the in-progress refusal's way forward fails for non-writers — fixed as proposed: card 4 also names `git reset --hard` with no commit, admitted in the tent, which removes the merge state.
- way-forward, LOW, several shim refusals name only the host shell — fixed as proposed: card 6 gives each form its own way forward (new commit for `--amend`, `-m`/`-F` alone, drop the option or unset the variable, stage whole files).
- way-forward, LOW, the not-a-commit refusal's way forward repeats the refusal — fixed as proposed: card 4 names a commit of the code store, as `git log` lists it.
- way-forward, LOW, a hook runner that stashes stops every commit — fixed as proposed: card 6's stash refusal names `--no-verify` for a hook's stash, and card 7 states the bound.
- forced-edits, LOW, `internal/creelengine/doc.go:308` lists the broker verbs — fixed as proposed: card 5 adds broker-git to that sentence.
- forced-edits, LOW, `pattern/PATTERN-lym-files.md` lacks the shim root's bullet (line 101 confirmed) — fixed as proposed: card 1 extends it.
