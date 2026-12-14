```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness review of the diff's new and changed functions, each run against concrete inputs.

**Functions and branches run**

| Code | Cases run | Result |
|---|---|---|
| `Read`, `readGlobalOptions`, `joinDir`, `splitAlias`, alias loop | empty argv, `-C ""`, `-c`, `--config-env=k=V`, `--git-dir=`, unterminated quote, `!` alias | correct |
| `Read` table dispatch | `git stage -A` | F3 |
| `decideInRepo`, `refuseRedirected` | foreign repo, inside `.git`, location variable, redirected option | correct |
| `isHookAdd`, `decideHookAdd` | subdirectory, outside cwd, empty `AdminDir` | correct |
| `rewritePathspecs` | `.` at root and subdirectory, `../x`, absolute worktree root | correct |
| `readAdd` | `add`, `-A dir`, `-u x`, `-A -u`, `""`, `:/a` | correct for argv; F6 for environment |
| `readCommit` | `-am`, `-qam`, `-F-`, bare `-m`, `-m ""`, paths | correct |
| `readReset` | bare, `--`, path, two positionals, `--keep`, `-p` | correct |
| `readBranch`, `readTag`, `readStash`, `readWorktree`, `readNotes`, `readReflog`, `readSymbolicRef`, `readHashObject`, `readApply` | listings and writes | correct |
| `readBranchSwitch` | `-b`, `--orphan`, `--track` | F5 |
| `Run`, `processEnv`, `realLookups`, `resolveCommit` | rev-parse failure, `:/text`, missing alias | correct |
| `forwardOperations`, `commitMessage` | missing `-F` file, empty message, broker refusal after stage | F2 |
| `runCommitHooks`, `hooksDir` | absent, non-executable, `--no-verify`, `hooksPath=/dev/null` | F1 |
| `cleanupMessage` | blank-only message, trailing whitespace | correct |
| `RunHostGitOperation`, `runHostStage`, `runHostCommit`, `runHostReset` | nothing to commit, moved ref, `-q` | F4 |
| `ReadHostGitFacts`, `readHead`, `readTargetFacts`, `hostGitFloor`, `trustedReflogHolds` | detached, unborn HEAD, non-commit target, no floor, no reflog | correct |
| `embeddedRepositories`, `walkStart`, `holdsGitEntry` | `.`, glob, `.git` element, plain file on path, vanishing directory | F7 |
| `ResetMoving` `ReadFloor` branch, `StageUpdate`, `StageUpdateIntoIndex`, `HasUnmergedEntries` | failed or empty floor, empty pathspecs | correct |
| `Decide` git rules, `checkGitRequest`, `admitReset` | nil body, short id, detached, symbolic HEAD, soft with merge | correct |
| `Handler.Serve`, `gitFacts`, `logGitServed` | decode failure, refusal before host read, facts error | correct |
| `brokercall` message, `Client.Git` | dropped exchange, nil `git` answer | correct |
| `RealGit`, `IsGitShimDir`, `StripGitShimDirs`, `GitShimDir`, `EnsureGitShimDir`, `declaredGitShimDir` | empty or relative PATH entry, link into root, equal or differing script | correct |
| `sessionPath`, `codeRunPath`, `tentConfinement`, env file third line | empty PATH, unset shim variable | correct |

**Findings**

**F1. MEDIUM, design.** `internal/gitshim/run.go`, `runCommitHooks`: `core.hooksPath=/dev/null` breaks every forwarded commit.
- This is the usual way to turn hooks off, and git treats it as "no hook".
- `os.Stat("/dev/null/pre-commit")` returns `ENOTDIR`, which `errors.Is(err, os.ErrNotExist)` does not match.
- The shim therefore fails with `read the pre-commit hook: ... not a directory`.
- Evidence: the hook loop's `if hook.skipped || errors.Is(err, os.ErrNotExist)` followed by `if err != nil { return ... }` (diff 010, run.go).

**F2. MEDIUM, design.** `internal/gitshim/run.go`, `forwardOperations`, with `decidegit.go`: `commit -a` leaves its stage in the index when the commit then fails for a reason the record's Bounds do not state.
- The update stage is sent first, and `decideGit` applies no HEAD or in-progress rule to a stage.
- On a detached HEAD, another branch or a conflicted merge, the stage lands and the commit is then refused.
- In the conflicted merge, the stage marks the conflicted files resolved with their conflict markers in them. `HasUnmergedEntries` is then false.
- A missing `-F` file or an empty message likewise fails after the stage. Git would leave the index untouched.
- D4's Bound states only the hook-failure case.
- Evidence: the operation loop in run.go, and `case HostGitStage` in `decideGit`, which checks only `Embedded`.

**F3. LOW, design.** `internal/gitshim/read.go`, `table`: `git stage`, git's builtin synonym of `add`, passes to the real git.
- It is in `builtins` but not in `table`, so `git stage -A` in the code store is never forwarded.
- An alias that expands to `stage` passes too.
- It writes the index and objects from the tent today, and will fail with a raw permission error once the object grant goes.
- Evidence: `builtins` contains `stage`; `table` has no `"stage"` key; `read == nil` returns `Pass`.

**F4. LOW, design.** `internal/fabricengine/hostgitrequest.go`, `runHostCommit` and `runHostReset`: `-q` is accepted and ignored.
- `git commit -qm x` still prints `[branch sha] x`, and `git reset --hard -q` still prints `HEAD is now at ...`. Real git prints nothing for either.
- D4 lists `-q` among the forwarded forms.
- `Operation` and `GitRequest` carry no quiet field, and the shim writes `answer.Stdout` unconditionally.
- Evidence: `readCommit` and `readReset` drop `-q`; `forwardOperations` writes `answer.Stdout`.

**F5. LOW, design.** `internal/gitshim/read.go`, `readBranchSwitch`: `git checkout -t origin/x`, `checkout --track` and `switch --track` create a branch but are passed.
- Only `-b`, `-B`, `-c`, `-C`, `--orphan`, `--create` and `--force-create` are matched.
- D4 refuses checkout and switch forms that create a branch.

**F6. LOW, design.** `internal/gitshim/read.go`, `Env` and `readAdd`: the pathspec environment variables are ignored.
- The flags `--literal-pathspecs`, `--icase-pathspecs` and their siblings are refused, but `GIT_LITERAL_PATHSPECS=1 git add 'a*.go'` is forwarded.
- The host's env keep list drops the variable, so it globs and stages files git would not have staged.
- Evidence: `locationVariables` and `pathspecOption` cover flags and locations only; `hostgitpolicy/grants.yaml` `env.keep`.

**F7. NIT, design.** `internal/fabricengine/hostgitrequest.go`, `embeddedRepositories`: any `os.ReadDir` error fails the whole stage.
- A directory removed between the listing and the read, by a concurrent build for example, turns `git add -A` into exit 1. So does an unreadable directory.
- Evidence: the `if err != nil { return nil, fmt.Errorf("fabricengine: list %s ...") }` branch.

**Tool calls**
1. Read `gatecli/tenting.go`, searched for `Inside()` and read the agent policy's `env` section: needed to check the PATH override against code runs inside a tent and any policy-set PATH.
2. Read `StageIntoIndex` and `dotgit.ParseHead`, and located the `destroy.go` primitives: their bodies were not in context.

I created no throwaway repositories.
