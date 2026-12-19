# Card 5 — resolved-path

**Create:**
- `plan:internal/tenting#ResolvedPath` -> `func ResolvedPath(path string) string`
- `plan:internal/shuttleengine#revivalPath` -> `func revivalPath(seams tenterSeams, tenterPath string) (tentPath, error)`
- `plan:internal/shuttleengine#launchVars` -> `func launchVars(worktree, codeStore string) string`

**Edit:**
- `internal/tenting#Confinement`
- `internal/tenting#Confinement.LineWithEnv`
- `internal/shuttleengine#tentPath`
- `internal/shuttleengine#sessionPath`
- `internal/shuttleengine#codeRunPath`
- `internal/shuttleengine#tentConfinement`
- `internal/shuttleengine#reviveLine`
- `internal/tenting_test#TestConfinement_Line`
- `internal/shuttleengine#quietTentSockets`
- `internal/shuttleengine#startTentSession` -> `func startTentSession(t *testing.T, cfg Config, tenter string, accounts *scriptedTentAccounts, path func() string) (string, string, string, error)`
- `internal/shuttleengine#TestTentAccount`
- `internal/shuttleengine#TestRunner_StartsSessionsInTenter`
- `internal/shuttleengine#TestCodeRunConfinement`
- `internal/shuttleengine#codeRunVars`
- `internal/shuttleengine#tentVars`
- `docs/overview.md`
- `internal/shuttleengine/doc.go`

**Uses:**
- `internal/tenting#outerPathTail`
- `internal/tenting#StripGitShimDirs`
- `internal/shuttleengine#TestRevivalLine`

**Intent:**
Give a launch's and a code run's tent a `PATH` with every link resolved (D6), so fnm's Node, reached through `/run/user/<uid>/fnm_multishells/<id>/bin`, is found at its install beneath the granted `node-versions`.

- `tenting.ResolvedPath(path)` resolves each entry of the list `path` through `filepath.EvalSymlinks`.
  It keeps the resolved entry, drops an entry that resolves nowhere or is empty, and joins the rest with the list separator in order.
  It runs no tool and keeps duplicates.
  It goes in a new file `internal/tenting/resolvedpath.go` with a file header, since `tenting.go` is near the file-length cap.
- `Confinement` gains `OuterPath string`: the literal PATH a line's program gets after `PathPrefix`, in place of the outer shell's.
  `LineWithEnv` writes `PATH=<PathPrefix>:<OuterPath>` as one quoted word when both are set.
  It keeps today's `'PATH=<PathPrefix>':"$PATH"` when `OuterPath` is empty, so a revival's line is unchanged.
  `Argv` ignores it as it ignores `PathPrefix`.
- `tentPath.Path` now also serves a program with a shim directory: there it is the literal rest of PATH after the shim, empty for the pane shell's own.
- `sessionPath`, which serves a launch from `Runner.checkTenterStart` alone, answers the shim directory and the process's PATH.
  That PATH is read through `seams.path`, as `codeRunPath` reads it, with every git shim directory stripped by `tenting.StripGitShimDirs`, then passed through `ResolvedPath`.
  The shim directory goes first, as today.
- `revivalPath` answers what `sessionPath` answers today, the shim directory alone.
  `reviveLine` calls it in place of `sessionPath`, so a revival takes nothing of the reviving process's PATH.
- `codeRunPath` passes its stripped PATH through `ResolvedPath`.
- `tentConfinement` sets `confinement.OuterPath` to `path.Path` when `path.ShimDir` is set.
  It still sets `env["PATH"]` to `path.Path` when it is not.
- The operator's own tented launch, `internal/claudecli`'s `operatorLaunchInTenter`, builds its program through `Confinement.Argv`, which ignores `OuterPath`.
  It keeps the PATH tenter's `env.keep` passes, unresolved, since D6 names only the code-run PATH and a launch's pane line.
- `docs/overview.md`'s sentence that puts the shim directory first on a tented session's PATH gains the resolution.
  It says the rest of a launch's or code run's PATH is lym's own with every link resolved and missing entries dropped, and that a revival keeps the pane shell's.
- `internal/shuttleengine/doc.go`'s sentences on the session's PATH and on the PATH of code lym runs say the same:
  a launch's and a code run's PATH is lym's own with every link resolved, and a revival keeps the pane's.

Tests:
- `quietTentSockets`' default PATH becomes `/usr/bin`, a directory no Linux makes a link, so a resolved PATH equals the literal.
  Its doc comment says so.
- `codeRunVars` wants `'PATH=/usr/bin'`.
  `launchVars(worktree, codeStore)` is `tentVars` with `'PATH=/shim/x:/usr/bin' ` in place of `'PATH=/shim/x':"$PATH" `.
  `tentVars`' doc says it is a revival's words.
- `TestRunner_StartsSessionsInTenter` (tier0): `wrappedCmd`, `wrappedResumeCmd`, `hubLine`, `gitCheckLine` and the `Open` subtest want `launchVars`.
  Every other check is unchanged.
- `TestCodeRunConfinement` (tier0) wants `PATH` `/usr/bin` in its env.
- `startTentSession` takes `path`, which it sets as the fixture runner's `tenter.path` when non-nil.
- `TestTentAccount` (tier0): its session rows want `launchVars` words through `startTentSession`.
  `ACodeRunStartedWithTheShimDirectoryOnPathGetsAPathWithoutIt` sets `shimDir + ":/usr/bin"`.
  `ARevivalTakesNothingFromTheStartingProcesssPath` stays as it is.
  A `linkedPath` column builds a PATH of a link to a fresh directory, then a missing directory, then `/usr/bin`.
  It wants that directory resolved with `filepath.EvalSymlinks`, then `/usr/bin`, with the missing one dropped.
  It is set on two new rows beside the shim row: `ASessionLaunchGetsItsPathWithEachLinkResolved`, which wants `'PATH=/shim/x:<dir>:/usr/bin'`,
  and `ACodeRunGetsItsPathWithEachLinkResolved`, which wants `'PATH=<dir>:/usr/bin'`.
- `TestConfinement_Line` (tier0) gains `WritesALiteralPathInPlaceOfTheShells`.
  Its confinement is `Tenter: /opt/bin/lym`, `PathPrefix: /shim/x`, `OuterPath: /usr/bin`, and it wants `'/opt/bin/lym' tenter run -- 'env' 'PATH=/shim/x:/usr/bin' 'sh' -c 'go test ./x'`.
- `TestRevivalLine` keeps `tentVars`, since a revival's line keeps `"$PATH"`.
These rows add about 0.2 seconds to one `tier0` run.

**ImpactSummary:** A launch's and a code run's tented PATH become literal and link-resolved; a revival's stays the pane shell's; every shuttleengine test that pins a launch line takes the literal PATH words.
