```yaml
lens: guard-reach
outcome: reported
```

Findings from the guard-reach lens: 1 blocking, 4 medium, 2 low.

1. **BLOCKING**, card 4 `RuleGitEmbedded` and `RuleGitPathspec`, card 3 `embeddedRepositories`. A pathspec with git's `:` magic gets past both checks on the broker path.
   - The `:` refusal sits only in the shim (card 6). Any tented process can build a git request itself through `Client.Git`.
   - Card 4's only pathspec check is `filepath.IsLocal`, which passes `:(glob)**`, `:/sub` and `:(icase)X`.
   - Card 3's walk reads such a pathspec as a literal directory name that does not exist. It finds no embedded repository, `Decide` admits the stage, and the host's `add -A -- <spec>` lets git apply the magic.
   - A nested repository's clean filter can then run during the host's add. The dependency's index-copy gitlink check runs only after the add has run.
   - Evidence: card 4 Intent's `RuleGitPathspec` bullet; card 3 "The facts" (the walk "starts at its longest directory prefix"); card 6, where the `:` refusal is `Read`'s alone.
   - Fix: refuse a pathspec opening `:` in `decideGit`, or have the host pass each pathspec as `:(literal)`.

2. **MEDIUM**, card 5 `Handler.gitFacts` ahead of card 4's `RuleGitRequest` and `RuleGitPathspec`. Several of `Decide`'s request refusals cannot be reached as written, because `gitFacts` acts on the request before `Decide` sees it.
   - `gitFacts` builds the operation with `hostGitOpOf(req.Git)` and calls `ReadHostGitFacts` before `Decide` runs.
   - With no `Git` body, `hostGitOpOf` meets a nil pointer before the "no Git body" refusal.
   - An `Op` outside the three reaches `ReadHostGitFacts` with an unknown kind.
   - A pathspec such as `../../..` makes the host walk directories outside the worktree before `RuleGitPathspec` refuses it.
   - Evidence: card 5 "The handler" (`gitFacts` "before `Decide`"); card 4 `RuleGitRequest` bullet, whose named input is "a hand-made request".
   - Fix: check the body, the op and the pathspecs before any facts are read, or have `gitFacts` read nothing for a malformed request.

3. **MEDIUM**, card 4: `RuleGitRequest` for a target that `TargetIsCommit` denies cannot be reached.
   - Card 3 reads `TargetOnOwn` (an ancestor check), the floor containment (`TargetHoldsFloor`) and the reflog membership for every reset.
   - For an id that names no commit those reads fail, and card 3 says "A failed read is the error". `Serve` answers that raw error, never the refusal.
   - Evidence: card 3 "The facts" (the reset bullet, and "A failed read is the error"); card 4 "`RuleGitRequest` again for a reset target that `TargetIsCommit` denies".
   - Fix: have `ReadHostGitFacts` skip the ancestry, floor and reflog reads when `TargetIsCommit` is false.

4. **MEDIUM**, card 6: the `--git-dir` and `--work-tree` refusals never fire for the case they exist for.
   - `realLookups`' `Repo` runs `rev-parse` from the effective directory and does not hand on the call's `--git-dir` or `--work-tree` global options.
   - So `git --git-dir=<code store> commit -m x`, run from `/tmp` or a `.scratch/` repository, reads as another repository and passes untouched to the real git, which writes the code store.
   - The refusal fires only when the effective directory already lies in the code store.
   - The `GIT_DIR` variable is caught, since the child inherits it; the flags are not.
   - Evidence: card 6 "Reading (D3)", where a non-code-store `CommonDir` "passes untouched"; card 7, `Repo` "from it".
   - Fix: route on the repository those options name, or refuse them whenever their value resolves into `CodeStore`.

5. **MEDIUM**, card 8 `forAgent` filling `git_shim_dir`: a code run started inside a tent with another lym binary fails.
   - `forAgent` calls `EnsureGitShimDir(tenterPath)` for every start the policy fills, code runs included.
   - Code runs are resolved from inside a tent too (`CodeRunConfinement`'s doc: "Resolved inside a tent it checks neither").
   - When the tented lym is a different binary (an agent's `go run`, or a lym built in the worktree), its shim directory is missing. The mkdir and write land in the per-user state directory, which the tent grants only `[read]`, so they fail and the code run is refused.
   - Card 9 gives code runs no shim directory, so the write serves nothing there.
   - Evidence: card 8 "The directory" ("it runs for every tented start, revival and code run"); `internal/shuttleengine/tenter.go:145`, where `codeRunConfinement` calls `tentConfinement`.
   - Fix: fill the placeholder for a code run without writing, for example with an existing directory, or skip `EnsureGitShimDir` inside a tent.

6. **LOW**, card 5 `Client.Git`: the "answer with no `Git`, naming an older daemon" error describes a state an older daemon cannot produce.
   - A daemon that predates `broker-git` fails `IsBrokerVerb` and answers `creel: unknown verb`.
   - `Client.Broker` retries that and then fails with `ErrBrokerUnreachable`, so the call never reaches the empty-`Git` branch.
   - Evidence: `internal/creelengine/brokercall.go:129-132`; card 5 "The client".
   - Fix: write the branch as a fail-loud wiring guard rather than an older-daemon refusal.

7. **LOW**, card 3 `ReadHostGitFacts` prime refusal: as a fail-loud wiring guard it is correctly unreachable. Card 5 opens no `HostGit` and reads no facts for a worktree without a slug, and the dependency's `OpenHostGit` already refuses the prime. That gives two guards for one site, and the card could say the second is redundant.

Further tool calls: one. I grepped `driftengine/steprun.go`, `languageconfig/renamecheck.go`, `hardencli/cli.go` and `sourceformat/format.go` to see where their confinements come from, since the exploration only named their `Line` calls. `hardencli` and `driftengine` go through the code-run confiners, and `renamecheck`'s `confine()` I did not trace. No finding came of it.
