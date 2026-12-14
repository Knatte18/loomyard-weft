# Card 8 — gitshim-run

**Create:**
- `plan:internal/gitshim#Streams` -> `type Streams struct`
- `plan:internal/gitshim#Broker` -> `type Broker interface`
- `plan:internal/gitshim#Run` -> `func Run(args []string, streams Streams, dial func() (Broker, error)) int`
- `plan:internal/gitshim#realLookups` -> `func realLookups(env Env) Lookups`
- `plan:internal/gitshim#hooksDir` -> `func hooksDir(env Env) (string, error)`
- `plan:internal/gitshim#commitMessage` -> `func commitMessage(op Operation, dir string, stdin io.Reader) (string, error)`
- `plan:internal/gitshim#runCommitHooks` -> `func runCommitHooks(env Env, op Operation, message string) (string, error)`
- `plan:internal/gitshim#cleanupMessage` -> `func cleanupMessage(message string) string`
- `plan:internal/gitshim#execGit` -> `var execGit = syscall.Exec`
- `plan:internal/gitshim_test#TestRun_RunsTheHooksAndForwardsOrPasses` -> `func TestRun_RunsTheHooksAndForwardsOrPasses(t *testing.T)`
- `internal/gitshimcli/doc.go`
- `plan:internal/gitshimcli#Command` -> `func Command() *cobra.Command`

**Edit:**
- `internal/gitshim/doc.go`
- `cmd/lym#newRoot`
- `PATTERN.md`
- `pattern/PATTERN-gitrepo-client-boundary.md`
- `pattern/PATTERN-cwd-resolution.md`
- `cmd/lym#TestSkipStencilSeed_HonoursTheAnnotation`
- `docs/overview.md`
- `internal/gitshim_test#TestMain`
- `internal/lymcwd#enforcementAllowlist`
- `cmd/lym#excludedModules`

**Uses:**
- `internal/gitshim#Read`
- `internal/gitshim#Lookups`
- `internal/gitshim#Env`
- `internal/gitshim#Operation`
- `internal/gitexec#RealGit`
- `internal/gitexec#RunWithEnv`
- `internal/gitexec#GitError`
- `internal/clihelp#SkipStencilSeedAnnotation`
- `internal/strandbroker#GitRequest`
- `internal/strandbroker#GitAnswer`
- `internal/strandbroker#Client.Git`
- `internal/creelcli#GitBroker`
- `internal/tenting#CodeStoreEnv`
- `internal/tenting#WorktreeEnv`
- `internal/lymcwd#Getwd`

**After:**
- `2-gitexec-real-git`
- `6-broker-git-verb`
- `7-gitshim-reading`

**Intent:**
The shim's shell and the hidden `lym gitshim` verb (D1, D3, D4, D5): it runs `Read`'s decision.
The code goes in a new file `internal/gitshim/run.go`; `internal/gitshimcli` (new) holds the cobra verb.

**Run.** `Run` resolves the real git with `gitexec.RealGit` (D2), builds `Env` from the process environment (`tenting.CodeStoreEnv`, `tenting.WorktreeEnv`, the five location variables, the working directory read with `lymcwd.Getwd()`, and `AdminDir` from `dotgit.Read` of the worktree when it is set) and `realLookups(env)`, and calls `Read`.
Every git read of the shim's own goes through `gitexec.RunWithEnv`, which starts the real git (card 2), logs the spawn and reports a non-zero exit as a `*gitexec.GitError`.
The only raw spawns are the two the pattern's exception names: the exec of the agent's own argv and the hook runs.
`realLookups` reads:
`Alias` as `config --get alias.<name>`, with the call's `-c`, `--config-env`, `--git-dir` and `--work-tree` options, the long ones in their `=` form (gitexec reads the word after a long option as the subcommand), exit status 1 meaning no alias; `Repo` as one `rev-parse --path-format=absolute --git-common-dir --show-toplevel --show-prefix`, with the call's `--git-dir` and `--work-tree` in their `=` form (D3: the common dir and the toplevel in one read); `IsCommit`, with those two options too, as `rev-parse --verify --quiet <rev>` and then `rev-parse --verify --quiet <id>^{commit}` on the id it prints.
The two steps are needed because `:/<text>` takes the rest of the argument as the text to search, an appended `^{commit}` included.
`Repo` returns an error only for a failure that is no `*gitexec.GitError`.
On a `*gitexec.GitError` it answers `Toplevel` and `Prefix` empty, with the `CommonDir` from the first stdout line when git printed one, as it does inside a git directory, and an empty `CommonDir` otherwise, as in a bare repository found from the current directory.
`RealPath` is applied to `CommonDir` and `Toplevel` when non-empty, and never to the relative `Prefix`.
Each runs in the effective directory it is given, with the call's own `GIT_DIR` and `GIT_WORK_TREE` passed as extraEnv when set, since gitexec drops both from a child's environment and the call's target repository depends on them.
Beside these reads gitexec starts its `--version` probe once per process and, for a subcommand other than `config`, its config listing, so a routed call costs those processes beyond D3's one read.
- Pass: `execGit`, `syscall.Exec` in production, of the real git with the call's own argv and environment, so a pass-through costs no git process beyond the one it runs (D3); an exec failure prints and exits 127.
  `execGit` is a package variable only so the tests' in-process rows can swap it for one that fails the row, since a real exec would replace the test process.
- Refuse: the refusal on stderr, exit 1.
- Forward: `dial` builds the broker once; each operation in order becomes a `strandbroker.GitRequest`, sent with `Git`; the answer's stdout and stderr are printed, and a non-zero exit status ends the run with it.
  A reset first resolves `Rev` to a full commit id in `IsCommit`'s two steps, through `gitexec.RunWithEnv` in the tent.
  A commit first builds its message with `commitMessage`: the `-m` values joined by a blank line, or the `-F` file read inside the tent relative to the effective directory, or stdin for `-F -` (D4: the host reads no file the agent names).
  It writes the message to `COMMIT_EDITMSG` in the admin dir, runs `runCommitHooks`, reads the file back as the hooks left it, applies `cleanupMessage` (git's `whitespace` cleanup for `-m` and `-F`: trailing whitespace, leading and trailing blank lines and repeated blank lines dropped) and refuses an empty result as git does (`Aborting commit due to empty commit message`).
  For `commit -a` the update-mode stage goes first and the hooks run after it, so they see the index the commit writes (D4).
  A dial or broker failure prints its error, which names its way forward, and exits 1; the shim never falls back to the real git for a forwarded call (D5).
- `runCommitHooks` runs the repository's `pre-commit` (skipped by `--no-verify`), `prepare-commit-msg` with `COMMIT_EDITMSG` and `message`, and `commit-msg` with `COMMIT_EDITMSG` (skipped by `--no-verify`), each found in the directory `hooksDir` answers and run only when executable, from the worktree root, inside the tent, each run logged through `internal/logger` as `PATTERN-child-processes` asks.
  `hooksDir` reads `config --type=path --get core.hooksPath` through `gitexec.RunWithEnv` in the worktree root, joining a relative value onto that root, and answers `<CodeStore>/hooks` when the key is unset.
  It never reads `rev-parse --git-path hooks` through gitexec: every gitexec git but `git config` takes `-c core.hooksPath=<lym's hooks directory>`, so that read would name lym's directory and no hook of the repository would run.
  Each runs with git's linked-worktree environment on git 2.53.0: `GIT_DIR=<AdminDir>` and `GIT_INDEX_FILE=<AdminDir>/index` added to the process's own, the PATH that holds the shim included, so a hook's `git add` reaches the shim and passes as the hook's `add` (D4).
  A hook that exits non-zero stops the commit, its output already printed, and the shim exits with its status.
  `post-commit` and the other hooks that cannot stop a commit do not run (D4's Bound).
  Bound: a hook runner that stashes, to set unstaged changes aside, meets the shim's stash refusal, which stops that commit; its way forward names `--no-verify`, which skips the hook.

**The verb.** `gitshimcli.Command` answers the hidden `gitshim` verb (`Hidden: true`, the internal audience annotation as `broker-run` carries), with flag parsing off so every argument reaches `Run`;
its `dial` is `creelcli.GitBroker` over the location `lymcwd.ResolveWorktree` resolves from `LYM_WORKTREE`, and it sets the process's exit status to `Run`'s with `clihelp.SetExit`.
`cmd/lym`'s `newRoot` adds it to the root, the one subtree under the one root (`PATTERN-cli-cobra`); the script card 9 writes calls it.
The command also carries `clihelp.SkipStencilSeedAnnotation: clihelp.AnnotationEnabled`, as creel's hot-path commands do:
without it the root pre-run's stencil seed pass would run on every tented git call, and could commit the board's stencils in Bolt and start the board's pusher from inside the tent.
`TestSkipStencilSeed_HonoursTheAnnotation` gains a row asserting that `gitshimcli.Command()` carries it, which adds about 0.1 seconds to a tier0 run.
The rest of the root pre-run starts no git process.
It exports the trace id variable, which the exec'd git and a hook then inherit beside the call's own environment, captures the log header, resolves the working directory's hub in process for the pause gate and the two orch notifiers, and installs in-process seams;
the host-wait limit returns at once for an internal command.
Card 11's pass-through figure measures these together with the process start.
What it lets through: a forwarded call reaches the host only as a typed request the broker judges (D6), and every other call runs the real git with the tent's own rights, so the verb grants nothing the session lacks.

**Docs and pattern.** `internal/gitshim/doc.go` gains the run: pass by exec, forward by the broker, the hooks inside the tent, and D4's Bounds (a hook failure after `-a`'s stage leaves the stage; the refused list is a message aid; the shell guard's `amend` row and the shim's refusal).
`PATTERN-gitrepo-client-boundary` changes as the decision record's `## PATTERN changes` declares; `PATTERN.md`'s entry line becomes:

```
- `PATTERN-gitrepo-client-boundary` — Running git or writing remote-tracking refs: via gitexec/gitrepo, raw if pinned; lym hooks only, no repo programs (tent shim: agent git, hooks in-tent), freeze while a `git_check` start runs; fabric parses no git output, gitrepo/dotgit do; fetch/pull/push under remote-refs lock. (test) — [background](pattern/PATTERN-gitrepo-client-boundary.md)
```

`pattern/PATTERN-gitrepo-client-boundary.md`'s opening paragraph is brought to the entry's text, and its Repository programs section, where it says a process inside a tent runs git itself, says that this git is the real git, the first `git` on PATH that is no shim, which every `gitexec` spawn resolves through `RealGit`,
and states the shim's exception: `lym gitshim` passes the agent's own git calls through to the real git, raw, and runs the repository's commit hooks inside the tent, while the host runs none (the decision record's Review criterion).
`pattern/PATTERN-cwd-resolution.md`'s bullet that bans raw `os.Getwd` and `git rev-parse --show-toplevel` outside `lymcwd` gains one exception: the tent's git shim reads with that flag the toplevel of the repository a call names, to compare it with `LYM_WORKTREE`, and resolves no lym root.
Its entry line in `PATTERN.md` stays as it is.
`docs/overview.md`'s package tree gains a line each for `internal/gitshim/` and `internal/gitshimcli/`.

**Guard allowlists.** Two repo-wide guard tests each gain one entry.
`internal/lymcwd`'s `enforcementAllowlist` gets the key `internal/gitshim/run.go`, with the reason that the shim reads the toplevel of the repository a call names, in the same read as its common dir (D3), to compare it with `LYM_WORKTREE`, and resolves no lym root.
`run.go` keeps `--show-toplevel`: no other `rev-parse` flag replaces it to get past the scan.
`cmd/lym`'s `excludedModules` gets the key `gitshim`, with the reason that a tented session's shim script is its one caller and a forwarded call needs a tent and a creel daemon, which no sandbox scenario builds; it is exercised by `internal/gitshim`'s and `internal/creelcli`'s own tests.

**Test.** Card 7 created `internal/gitshim/testmain_test.go`, whose `TestMain` calls `os.Exit(tmuxkit.Main(m))`; this card edits it, and its header comment with it.
When the test binary's first argument is the shim's marker, `TestMain` runs `gitshim.Run` over the remaining arguments and exits with its status, so a row can run the binary as the shim.
This dispatch comes before `tmuxkit.Main`, which exits 2 on a positional first argument.
Otherwise it calls `gitkit.HermeticGitEnv()`, as `cmd/lym`'s `TestHermeticGitEnv_GitSpawningPackagesHaveTestMain` requires of a package whose tests spawn git, and then `os.Exit(tmuxkit.Main(m))`.

`TestRun_RunsTheHooksAndForwardsOrPasses`, tier1, in `gitshim_test`, builds a code store with a linked worktree with gitkit, sets `LYM_CODE_STORE` and `LYM_WORKTREE` with `t.Setenv` (not parallel), swaps `execGit` for one that fails the row, and hands `Run` a recording broker, so no daemon runs:
`commit -m` forwards one commit request with the message; `commit -F -` takes stdin;
`reset :/<subject>` forwards a mixed reset to that commit's full id;
`commit -am` forwards a stage in update mode, then a commit, and its `pre-commit` hook, which records the recording broker's calls so far, sees the stage already sent;
a failing `pre-commit` forwards nothing and exits with the hook's status; `--no-verify` skips it, while `prepare-commit-msg` still runs;
a `core.hooksPath` set to a relative directory in the store's config runs that directory's `pre-commit`;
a `commit-msg` hook that rewrites the file forwards the rewritten text; `prepare-commit-msg` gets `COMMIT_EDITMSG` and `message`;
a refused `branch -D` exits 1 naming the host shell and forwards nothing;
a `commit -m` whose dial fails exits 1 with the dial's error and starts no git (`execGit` not called, the commit not in the store);
`git rev-parse HEAD` in a scratch repository outside the store, run as a child of the test binary started as the shim through `TestMain`, prints that repository's head, the pass-through,
and a `commit --allow-empty -m x` run the same way from the store's worktree, with `GIT_DIR` and `GIT_WORK_TREE` naming that scratch repository, lands there;
`git symbolic-ref HEAD refs/heads/x`, run the same way in a bare repository under the test's temp directory, succeeds and moves that repository's `HEAD`;
`git update-ref refs/heads/x HEAD`, run the same way from the store's own git directory, exits 1 naming the host shell and creates no ref.
It adds nothing to a tier0 run.

**ImpactSummary:** A new hidden verb under the root and a new package; `newRoot` gains one subtree; the cwd and sandbox-coverage guards each admit one new entry; one pattern entry and two pattern backgrounds change text only.

**Commit:** 8: Run the git shim as the hidden lym gitshim verb
