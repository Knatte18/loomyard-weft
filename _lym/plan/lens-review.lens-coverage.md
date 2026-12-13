```yaml
lens: coverage
outcome: reported
```

Coverage lens: every decision and criterion of the record traced to a card and a planned test, plus the critical branches.

**Findings**

1. MEDIUM — D2, gitexec acceptance criterion. Card 2's only test, `TestRealGit_SkipsEveryShimDirectory`, calls `RealGit` directly.
   - No planned test reaches the four spawn sites card 2 rewires: `internal/gitexec#probeGitVersion`, `#listConfig`, `#configuredURL` and `#gitCommandLine`.
   - So a site left on the literal `"git"` passes every gate. Inside a tent, that site then reaches the shim, which refuses lym's own `-c` forms on `add`, `commit` and `reset` (D2's rationale).
   - Fix: add a row that runs `gitexec.Run` (or `RunGit`) with a shim directory first on PATH. That directory holds a `git` that records its call, and the row asserts the recorder was never run.
   - Evidence: `02-gitexec-real-git.md` Test paragraph; the current `"git"` spawns at `internal/gitexec/freeze.go:92,96`, `repoconfig.go:205` and `hostgate.go:103`.

2. MEDIUM — D6, the floor's fallback. The floor read when no tracking ref exists has no test that reads it from git: the merge base of `OwnTip` with the parent branch.
   - That parent branch comes from `ReadOriginFor`'s `ParentBranch`, using the local tip, else origin's tracking ref.
   - `TestDecide` feeds `Floor` and `TargetHoldsFloor` by hand. Card 3's tier1 rows cover only the case where a tracking ref exists.
   - This branch guards a rewrite of pushed history, so a wrong operand lets a reset land below the floor.
   - Fix: add a row to `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` on a pair with no origin tracking ref, asserting `Floor` equals the merge base with the parent branch.
   - Evidence: `03-fabricengine-host-git-request.md`, the Facts bullet on the floor and the Test rows.

3. MEDIUM — D4, a reset with no mode. Card 6 forwards only `reset` given `--soft`, `--mixed` or `--hard`, and does not say how `git reset <commit>` with no mode is read.
   - git takes that form as `--mixed`, and it moves the branch.
   - If it falls to "pass", the agent's own git moves the code store's ref directly, which nothing refuses until D8's grants land.
   - If it falls to "any other flag", it is refused although D4 forwards a reset.
   - `TestRead` has no row for it.
   - Fix: state that no mode reads as `--mixed`, and add the row `reset HEAD~1` → forward mixed.
   - Evidence: `06-gitshim-reading.md`, the table's forwarded `reset` bullet and the `TestRead` rows.

4. LOW — D7 and D6, the embedded-repository refusal. Card 3 reads `Unmerged` with `ConflictedFiles` for every operation.
   - `ConflictedFiles` runs `git diff --name-only --diff-filter=U` against the worktree, before `Decide` refuses a stage over an embedded repository.
   - That rule exists because a worktree read can run a nested repository's clean filter.
   - Fix: read `Unmerged` only for a `--soft` reset (the one rule that needs it), from the index alone, such as `ls-files -u` through `IndexEntriesIn`. Card 4's tier1 test asserts the marker absent, so a filter run fails the gate rather than shipping.
   - Evidence: `internal/gitrepo/merge.go:158`; `03-fabricengine-host-git-request.md`, the `Unmerged` bullet.

5. LOW — D4, how hooks run around `commit -a` and `--no-verify`. `TestRun_RunsTheHooksAndForwardsOrPasses` leaves two of D4's statements unasserted:
   - the hooks run between `-a`'s stage and the commit;
   - `prepare-commit-msg` still runs under `--no-verify`.
   - Evidence: `07-gitshim-run.md` Test paragraph against D4's hook bullets.

6. LOW — D6, the trusted reflog under the daemon's settings. Card 3's reflog row runs without `gitexec.StopReflogs`, which the daemon turns on at its start (card 5).
   - The production setting, `core.logAllRefUpdates=false` appending to an existing reflog, is therefore never shown to keep the marked entry.
   - Card 10's tier-2 rows run under it but assert no reflog content.
   - Evidence: `03-...` Test, last row; `05-broker-git-verb.md`, "No reflog through a link".

7. LOW — D5, no fallback. Nothing tests that a failed dial or broker exchange exits 1 without running the real git for a forwarded call.
   - Evidence: `07-gitshim-run.md`, the Forward bullet and the Test rows.

**Outside this lens**
- Card 8 has `forAgent` call `EnsureGitShimDir(tenterPath)` for every start whose policy declares the placeholder.
- After the grant lands, the shuttleengine line tests whose fixtures use the shipped policy would write under the real user state directory unless they set `XDG_STATE_HOME`.
- Those tests are `TestTentAccount`, `TestCodeRunConfinement` and their neighbours. Card 8 lists none of them, and its ImpactSummary says the fixtures start as before.
- The forced-edits lens should check this.

**Tool calls**
- Read `internal/gitrepo/merge.go`'s `ConflictedFiles`: my context did not hold which git command it runs.
