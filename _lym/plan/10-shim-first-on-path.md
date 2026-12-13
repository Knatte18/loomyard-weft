# Card 10 — shim-first-on-path

**Edit:**
- `internal/shuttleengine#tentConfinement` -> `func tentConfinement(tenterPath string, cfg Config, worktreeRoot, sessionOwner string, reader TentAccountReader, resolve func() (TentAccount, error), path tentPath) (tenting.Confinement, error)`
- `internal/shuttleengine#codeRunConfinement`
- `internal/shuttleengine#reviveLine`
- `internal/shuttleengine#Runner.checkTenterStart`
- `internal/shuttleengine#tenterSeams`
- `internal/shuttleengine#TestTentAccount`
- `internal/shuttleengine#TestRunner_StartsSessionsInTenter`
- `internal/shuttleengine#TestLaunchInTenter`
- `internal/shuttleengine#TestRevivalLine`
- `internal/shuttleengine#TestCodeRunConfinement`
- `internal/shuttleengine/claudeengine#envFileContentPosix`
- `internal/shuttleengine/claudeengine#TestEnvFile_DefaultStdinIsDevNull`
- `docs/overview.md`

**Create:**
- `plan:internal/shuttleengine#tentPath` -> `type tentPath struct`
- `plan:internal/shuttleengine#sessionPath` -> `func sessionPath(seams tenterSeams, tenterPath string) (tentPath, error)`
- `plan:internal/shuttleengine#codeRunPath` -> `func codeRunPath(seams tenterSeams) tentPath`

**Extends:**
- `internal/shuttleengine/doc.go`
- `internal/shuttleengine/claudeengine/doc.go`

**Uses:**
- `plan:internal/tenting#GitShimDir`
- `plan:internal/tenting#GitShimRoot`
- `plan:internal/tenting#GitShimDirEnv`
- `plan:internal/tenting#StripGitShimDirs`
- `internal/tenting#Confinement`
- `internal/shuttleengine/claudeengine#envFileContentWindows`

**After:**
- `9-tenter-shim-grant`

**Intent:**
D1: the shim directory first on PATH for every LLM session the shuttle starts, through the confinement environment `tentaccount.go` builds, so both engines get it through one channel; and removed from PATH for every code run lym starts.

**The confinement's PATH.** `tentConfinement` gains `path tentPath`, which holds `Path` and `ShimDir`; it sets the confinement's `Env` entry `PATH` to `Path` and `tenting.GitShimDirEnv` to `ShimDir`, an empty `ShimDir` setting `GitShimDirEnv` to "" so the confinement removes the variable (an empty `Env` value removes it).
The agent policy keeps `PATH` and `LYM_*` in `env.keep`, so the session gets both.
- `sessionPath(seams, tenterPath)` answers `ShimDir` `tenting.GitShimDir(tenterPath)` and `Path` that directory followed by the starting process's PATH with every shim directory stripped (`tenting.StripGitShimDirs`), so a revival from inside nothing stacks.
  `Runner.checkTenterStart` (session start) and `reviveLine` (revival) pass it.
- `codeRunPath(seams)` answers no `ShimDir` and the starting process's PATH stripped of every shim directory (`tenting.StripGitShimDirs`), an unresolved shim root passed as empty.
  `codeRunConfinement` passes it; it is the one constructor of every code run's confinement (`CodeRunConfinement`'s callers: the gate's tier and build runs, `lym gate card-verify`, and webster's verify runs through `hubgeom`), so every code run lym starts, from a host shell or from inside a tent, runs with no shim directory on PATH (D1).
  Bound: a code run with tenting off gets the zero confinement and inherits PATH, which holds no shim outside a tent; a tented session cannot outlive the switch's restart.
- `tenterSeams` gains `path func() string`, nil meaning `os.Getenv("PATH")`, and `gitShimDir func(lymBinary string) (string, error)`, nil meaning `tenting.GitShimDir`, so the line tests render fixed values.
  The seams feed PATH and `LYM_GIT_SHIM_DIR` alone; the `git_shim_dir` placeholder is `forAgent`'s (card 9), and the line tests' policy fixtures declare no `git_shim_dir`, so their lines carry no `--set git_shim_dir=` and touch no state directory.
What it changes: a tented session's `git`, and that of every program its shells start (`go`, `npm`, a repository's hook runner), finds the shim first; nothing else on PATH moves.

**The Claude env file.** The Bash tool's env file prepends lym's install directory after the operator's rc has reordered PATH (`envFileContentPosix`), which would put that directory ahead of the shim.
`envFileContentPosix` gains a third statement after it: when `LYM_GIT_SHIM_DIR` is set and not empty, `PATH="${LYM_GIT_SHIM_DIR}:$PATH"`, so the shim stays ahead of lym's install directory; its doc comment says so.
`envFileContentWindows` stays as it is, since no tent runs on Windows.
`claudeengine/doc.go`'s sentence on the env file names the shim's line; `shuttleengine/doc.go` names the shim directory in the tented environment and its removal for code runs.
`docs/overview.md`'s passage on tented sessions says the shim directory goes first on a tented session's PATH and off every code run's.

**Tests.** The exact rendered lines of `TestRunner_StartsSessionsInTenter`, `TestLaunchInTenter`, `TestRevivalLine` and `TestCodeRunConfinement` gain the words their start now sets, from fixed seams: `'PATH=/shim/x:/usr/bin:/bin'` and `'LYM_GIT_SHIM_DIR=/shim/x'` for a session and a revival, `'PATH=/usr/bin:/bin'` and `'-u' 'LYM_GIT_SHIM_DIR'` for a code run, in `env`'s name order.
`TestTentAccount` gains rows: a session's and a revival's line put the shim directory first on PATH and set `LYM_GIT_SHIM_DIR`, and a code run's line, started with the shim directory first on the seam's PATH, holds a PATH with it removed.
`TestEnvFile_DefaultStdinIsDevNull`, tier1, gains rows that run the posix content under bash: with `LYM_BIN` and `LYM_GIT_SHIM_DIR` set, PATH opens with the shim directory, then lym's directory; with `LYM_GIT_SHIM_DIR` unset or empty, PATH is as before.
The tier0 rows add about 0.2 seconds to a tier0 run.

**ImpactSummary:** `tentConfinement` is re-signed and its three callers in tenter.go pass a path; every tented line gains the PATH and shim words; the posix env file gains one line that does nothing without the shim variable.

**Commit:** 10: Put the git shim first on a tented session's PATH and off a code run's
