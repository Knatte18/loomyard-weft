# Card 7 — gitshim-run

**Create:**
- `plan:internal/gitshim#Streams` -> `type Streams struct`
- `plan:internal/gitshim#Broker` -> `type Broker interface`
- `plan:internal/gitshim#Run` -> `func Run(args []string, streams Streams, dial func() (Broker, error)) int`
- `plan:internal/gitshim#realLookups` -> `func realLookups(realGit string) Lookups`
- `plan:internal/gitshim#commitMessage` -> `func commitMessage(op Operation, dir string, stdin io.Reader) (string, error)`
- `plan:internal/gitshim#runCommitHooks` -> `func runCommitHooks(realGit string, env Env, op Operation, message string) (string, error)`
- `plan:internal/gitshim#cleanupMessage` -> `func cleanupMessage(message string) string`
- `plan:internal/gitshim#execGit` -> `var execGit = syscall.Exec`
- `plan:internal/gitshim_test#TestMain` -> `func TestMain(m *testing.M)`
- `plan:internal/gitshim_test#TestRun_RunsTheHooksAndForwardsOrPasses` -> `func TestRun_RunsTheHooksAndForwardsOrPasses(t *testing.T)`
- `internal/gitshimcli/doc.go`
- `plan:internal/gitshimcli#Command` -> `func Command() *cobra.Command`

**Edit:**
- `internal/gitshim/doc.go`
- `cmd/lym#newRoot`
- `PATTERN.md`
- `pattern/PATTERN-gitrepo-client-boundary.md`

**Uses:**
- `internal/gitshim#Read`
- `internal/gitshim#Lookups`
- `internal/gitshim#Env`
- `internal/gitshim#Operation`
- `internal/gitexec#RealGit`
- `internal/strandbroker#GitRequest`
- `internal/strandbroker#GitAnswer`
- `internal/strandbroker#Client.Git`
- `internal/creelcli#GitBroker`
- `internal/tenting#CodeStoreEnv`
- `internal/tenting#WorktreeEnv`

**After:**
- `2-gitexec-real-git`
- `5-broker-git-verb`
- `6-gitshim-reading`

**Intent:**
The shim's shell and the hidden `lym gitshim` verb (D1, D3, D4, D5): it runs `Read`'s decision.
The code goes in a new file `internal/gitshim/run.go`; `internal/gitshimcli` (new) holds the cobra verb.

**Run.** `Run` resolves the real git with `gitexec.RealGit` (D2), builds `Env` from the process environment (`tenting.CodeStoreEnv`, `tenting.WorktreeEnv`, the five location variables, the working directory, and `AdminDir` from `dotgit.Read` of the worktree when it is set) and `realLookups(realGit)`, and calls `Read`.
`realLookups` runs the real git with `exec.Command`, logged through `internal/logger` as `PATTERN-child-processes` asks:
`Alias` as `git config --get alias.<name>` from the effective directory, `Repo` as one `git rev-parse --path-format=absolute --git-common-dir --show-toplevel --show-prefix` from it (D3: the common dir and the toplevel in one read), `IsCommit` as `git rev-parse --verify --quiet <rev>^{commit}`.
- Pass: `execGit`, `syscall.Exec` in production, of the real git with the call's own argv and environment, so a pass-through costs no git process beyond the one it runs (D3); an exec failure prints and exits 127.
  `execGit` is a package variable only so the tests' in-process rows can swap it for one that fails the row, since a real exec would replace the test process.
- Refuse: the refusal on stderr, exit 1.
- Forward: `dial` builds the broker once; each operation in order becomes a `strandbroker.GitRequest`, sent with `Git`; the answer's stdout and stderr are printed, and a non-zero exit status ends the run with it.
  A reset first resolves `Rev` to a full commit id with `git rev-parse --verify <rev>^{commit}` in the tent.
  A commit first builds its message with `commitMessage`: the `-m` values joined by a blank line, or the `-F` file read inside the tent relative to the effective directory, or stdin for `-F -` (D4: the host reads no file the agent names).
  It writes the message to `COMMIT_EDITMSG` in the admin dir, runs `runCommitHooks`, reads the file back as the hooks left it, applies `cleanupMessage` (git's `whitespace` cleanup for `-m` and `-F`: trailing whitespace, leading and trailing blank lines and repeated blank lines dropped) and refuses an empty result as git does (`Aborting commit due to empty commit message`).
  For `commit -a` the update-mode stage goes first and the hooks run after it, so they see the index the commit writes (D4).
  A dial or broker failure prints its error, which names its way forward, and exits 1; the shim never falls back to the real git for a forwarded call (D5).
- `runCommitHooks` runs the repository's `pre-commit` (skipped by `--no-verify`), `prepare-commit-msg` with `COMMIT_EDITMSG` and `message`, and `commit-msg` with `COMMIT_EDITMSG` (skipped by `--no-verify`), each found in the hooks directory `git rev-parse --git-path hooks` names and run only when executable, from the worktree root, inside the tent.
  Each runs with git's linked-worktree environment on git 2.53.0: `GIT_DIR=<AdminDir>` and `GIT_INDEX_FILE=<AdminDir>/index` added to the process's own, the PATH that holds the shim included, so a hook's `git add` reaches the shim and passes as the hook's `add` (D4).
  A hook that exits non-zero stops the commit, its output already printed, and the shim exits with its status.
  `post-commit` and the other hooks that cannot stop a commit do not run (D4's Bound).
  Bound: a hook runner that stashes, to set unstaged changes aside, meets the shim's stash refusal, which stops that commit; its way forward names `--no-verify`, which skips the hook.

**The verb.** `gitshimcli.Command` answers the hidden `gitshim` verb (`Hidden: true`, the internal audience annotation as `broker-run` carries), with flag parsing off so every argument reaches `Run`;
its `dial` is `creelcli.GitBroker` over the location `lymcwd.ResolveWorktree` resolves from `LYM_WORKTREE`, and it sets the process's exit status to `Run`'s with `clihelp.SetExit`.
`cmd/lym`'s `newRoot` adds it to the root, the one subtree under the one root (`PATTERN-cli-cobra`); the script card 8 writes calls it.
What it lets through: a forwarded call reaches the host only as a typed request the broker judges (D6), and every other call runs the real git with the tent's own rights, so the verb grants nothing the session lacks.

**Docs and pattern.** `internal/gitshim/doc.go` gains the run: pass by exec, forward by the broker, the hooks inside the tent, and D4's Bounds (a hook failure after `-a`'s stage leaves the stage; the refused list is a message aid; the shell guard's `amend` row and the shim's refusal).
`PATTERN-gitrepo-client-boundary` changes as the decision record's `## PATTERN changes` declares; `PATTERN.md`'s entry line becomes:

```
- `PATTERN-gitrepo-client-boundary` — Running git or writing remote-tracking refs: via gitexec/gitrepo, raw if pinned; lym hooks only, no repo programs (tent shim: agent git, hooks in-tent), freeze while a `git_check` start runs; fabric parses no git output, gitrepo/dotgit do; fetch/pull/push under remote-refs lock. (test) — [background](pattern/PATTERN-gitrepo-client-boundary.md)
```

`pattern/PATTERN-gitrepo-client-boundary.md`'s opening paragraph is brought to the entry's text, and its Repository programs section, where it says a process inside a tent runs git itself, says that this git is the real git outside the shim root, which every `gitexec` spawn resolves through `RealGit`,
and states the shim's exception: `lym gitshim` passes the agent's own git calls through to the real git, raw, and runs the repository's commit hooks inside the tent, while the host runs none (the decision record's Review criterion).

**Test.** `TestMain`, untagged, in a new file `internal/gitshim/testmain_test.go`, runs the package's tests under `gitkit.HermeticGitEnv()`, as `cmd/lym`'s `TestHermeticGitEnv_GitSpawningPackagesHaveTestMain` requires of a package whose tests spawn git, and, when the test binary is started with the shim's marker argument, runs `gitshim.Run` over the remaining arguments and exits with its status, so a row can run the binary as the shim.

`TestRun_RunsTheHooksAndForwardsOrPasses`, tier1, in `gitshim_test`, builds a code store with a linked worktree with gitkit, sets `LYM_CODE_STORE` and `LYM_WORKTREE` with `t.Setenv` (not parallel), swaps `execGit` for one that fails the row, and hands `Run` a recording broker, so no daemon runs:
`commit -m` forwards one commit request with the message; `commit -F -` takes stdin;
`commit -am` forwards a stage in update mode, then a commit, and its `pre-commit` hook, which records the recording broker's calls so far, sees the stage already sent;
a failing `pre-commit` forwards nothing and exits with the hook's status; `--no-verify` skips it, while `prepare-commit-msg` still runs;
a `commit-msg` hook that rewrites the file forwards the rewritten text; `prepare-commit-msg` gets `COMMIT_EDITMSG` and `message`;
a refused `branch -D` exits 1 naming the host shell and forwards nothing;
a `commit -m` whose dial fails exits 1 with the dial's error and starts no git (`execGit` not called, the commit not in the store);
`git rev-parse HEAD` in a scratch repository outside the store, run as a child of the test binary started as the shim through `TestMain`, prints that repository's head, the pass-through.
It adds nothing to a tier0 run.

**ImpactSummary:** A new hidden verb under the root and a new package; `newRoot` gains one subtree; the pattern entry and its background change text only.

**Commit:** 7: Run the git shim as the hidden lym gitshim verb
