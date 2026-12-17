```yaml
lens: code-correctness
outcome: reported
```

I worked the code-correctness lens: for each function and branch the diff adds or changes, I ran one concrete case through the code.

## Cases run

**gitexec/runner.go**

| Function or branch | Case run | Result |
|---|---|---|
| `runnerScript` | Inside tenter's namespace: sh is forked by tenter's init (`child_linux.go` runProgramAsInit), so `$PPID` is 1, `own_namespace=1`, and `kill -s KILL -- -1` runs after each git. Without namespaces the parent is tenter's restricted child, never PID 1, so nothing is killed. With stdin at EOF the loop ends and the shell exits 0. | correct |
| `start` | Second call while running returns nil. A first call failing with EAGAIN retries. A non-EAGAIN failure is stored in `broken` and is sticky. | correct; misattribution noted in F3 |
| `startOnce` | `cmd.Start` fails: exec closes the pipes and `r.cmd` stays nil. The ready line is missing: `endedShell`. A line other than `ready` from a live shell: requests are closed, the shell exits 0, and a generic error results. | correct |
| `endedShell` | Unfrozen tenter refusal (exit 125) gives `GitError{Args:nil, 125}`. Frozen exit 125 gives `FreezeRefusedError`. Signal (-1) or exit 0 gives a generic error. | wrong for a frozen policy refusal (F1) |
| `Run` | nil `extraEnv` gives `keptEnv(nil)`, which is nil. `fetch` is refused before any start. A failed start is returned with this call's args. A sticky broken error is returned with the first call's args. | F3 |
| `requestScript` | A value holding `'` is quoted (pinned by the test). A name that is not a valid shell name is refused. A missing cwd makes `cd` fail and returns exit 126. | different from before (F4) |
| `exchange` | Write to a dead shell fails with EPIPE, then `endedShell`. A mismatched answer line marks the runner broken. A non-numeric status returns an error without marking it broken; the stream is still in sync. A `.out` turned into a FIFO or a link is refused by `OpenBelow`. A removal error in the defer is joined, so `checkedResult` returns "", err. | correct |
| `writeSpoolFile`, `readSpoolFile` | A planted file is removed, then the file is created with O_EXCL. A missing `.out` (redirect failed) returns an open error. | correct |
| `Close` | Shell never started returns nil. A second Close returns nil. A broken runner has `cmd` nil and returns nil. A live shell: requests closed, shell exits 0, Wait returns nil. | correct |

**fabricengine/hostgit.go**

| Function or branch | Case run | Result |
|---|---|---|
| `openHostGitAt`, checkStart | Start refused unfrozen: `GitError` exit 125, which `asRefusal` turns into `HostGitRefusal`. Start refused under freeze: `FreezeRefusedError`, which is not mapped (F1). Start hangs: no bound (F2). | F1, F2 |
| `openHostGitAt`, failure path | `Close` after a failed Start: `runner.Close` sees `cmd` nil and returns nil. | correct |
| `openHostGitUnder` | `ForHostGit` fails before the runner exists. `HostGit.Close` checks for a nil runner. | correct |
| `HostGit.Close` | The runner ends before `removeStageDir`, so no git still runs while the spool directory is removed. | correct |
| Steps after a broken runner | Rollbacks go through `h.store`, which is unconfined: `unfinishedReset`, `releaseIndexLock`, the records move back. | correct |

**Other packages**

| Function or branch | Case run | Result |
|---|---|---|
| `gitrepo` `NewConfined` / `NewThroughRunner` / `run` | A `GitError` from either path still maps to (code, nil). | correct |
| `websterengine.wrappedGit` | `run` and `repo` go through the runner. In the webster reset, the runner stays open until `host.Close` in the defer. | correct |
| `tenting.ForHostGit` + `KeptEnv` | A missing grants file gives `envKeep` nil, so every extra variable is dropped; tenter refuses that start anyway. A parse error still carries a way forward. The host policy keeps `GIT_INDEX_FILE` and `GIT_OPTIONAL_LOCKS` and drops `GIT_LITERAL_PATHSPECS`, as before. | correct |

## Findings

**F1 — MEDIUM, design.** Location: `internal/fabricengine/hostgit.go:143-144` with `internal/gitexec/runner.go:182-183`.
When a git_check start is registered (production with a tented session), a host git policy refusal at `OpenHostGitFor` / `OpenHostGit` comes back as a `*FreezeRefusedError`, not as `HostGitRefusal`.
The policy's way forward is lost, and the message reads "git : not run, `lym tenter freeze` refused it".
- tenter's refusal status 125 (`tenting.go:165`) equals `freezeRefusedStatus` 125 (`freeze.go:28`).
- Under freeze, `endedShell` turns that exit into `FreezeRefusedError`, which `asRefusal` (`hostgit.go:256-261`) does not map.
- Before this change, the open's check start was an unfrozen `CheckLine`, and `checkHostGitStartUnder` (`hostgit.go:193-196`) mapped `ErrRefused` to `HostGitRefusal`.
- This hits every kind but a stage or a commit, and every `OpenHostGit` caller (host merge, webster reset, records).

**F2 — MEDIUM, design.** Location: `internal/gitexec/runner.go:158`, reached from `hostgit.go:143`.
The open's start has no time bound any more.
- `startOnce` blocks on `ReadString` for the ready line with no deadline.
- The old check start went through `CheckLine`, bounded by `checkLimit`/`checkTimeout`.
- `checkHostGitStartUnder` (`hostgit.go:198-199`) turned `ErrCheckTimedOut` into a "run the same command again once the machine is less busy" refusal; that path is now unreachable for host steps.
- A tenter start that hangs, such as one waiting on the probe lock, now hangs `OpenHostGitFor` and the broker request indefinitely.

**F3 — LOW, design.** Location: `internal/gitexec/runner.go:111-113`, `122` and `214`.
Start errors name the wrong command, or none.
- Once `start` fails, `r.broken` holds the error built with the first caller's args, and every later `Run(args2)` returns it unchanged. The error names a git command that is not the one that failed.
- `Start()` passes nil args, so its `GitError` renders as `git : exit 125` (`gitexec.go:150-151`) and its `FreezeRefusedError` as `git : not run, …`.

**F4 — LOW, design.** Location: `internal/gitexec/runner.go:232` (`cd -- cwd || exit 126`).
A cwd that git cannot enter used to fail the start of tenter (`cmd.Dir = cwd`) and came back as the raw error, which the `RunWrapped` contract says means "git could not run".
It now comes back as `*GitError{ExitCode: 126}`.
`gitrepo.run` (`gitrepo.go:127-128`) reads that as git exiting 126 with a nil err, so a raw-run caller sees a git exit code where it used to see an error.

No throwaway repositories were created.

Tool calls:
- Read `tenting/grantssections.go:38-60`, `GitError.Error` and `gitrepo.run`: the manifest lacked `readGrantsSections`' error text, `GitError`'s rendering of empty Args, and how `gitrepo.run` maps a `GitError`.
