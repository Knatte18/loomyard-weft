# Card 4 — gaterun-child

**Rename:**
- `internal/gatecli/child.go` -> `internal/gaterun/child.go`
- `internal/gatecli/child_unix.go` -> `internal/gaterun/child_unix.go`
- `internal/gatecli/child_windows.go` -> `internal/gaterun/child_windows.go`

**Create:**
- `internal/gaterun/doc.go`
- `plan:internal/gaterun#RunTiedChild` -> `func RunTiedChild(cmd *exec.Cmd, pipeWaitDelay time.Duration, niceness int, memoryLimit int64, started func(pid int)) (capKilled, carriedCapKilled bool, err error)`
- `plan:internal/gaterun#NewShellChild` -> `func NewShellChild(ctx context.Context, command string) *exec.Cmd`
- `plan:internal/gaterun#RunAtLowPriority` -> `func RunAtLowPriority(cmd *exec.Cmd) error`
- `plan:internal/gaterun#TerminatingSignals` -> `var TerminatingSignals []os.Signal`
- `plan:internal/gaterun#DefaultPipeWaitDelay` -> `const DefaultPipeWaitDelay = 10 * time.Second`

**Edit:**
- `internal/gatecli#execution.runBuild`
- `internal/gatecli#runInvocations`
- `internal/gatecli#expandPackages`
- `internal/gatecli#prebuildLym`
- `internal/gatecli#catchTerminatingSignals`
- `internal/gatecli/doc.go`

**Intent:** Start D1's move of the tier attempt's machinery into `internal/gaterun` (new), which both `lym` and `lymfarm` call: the tied child first.
Run `git mv` on the three child files first, then make only the edits the move forces.
The package clause becomes `gaterun`.
The members `gatecli` calls are exported under the names the `Create` handles give:
`runTiedChild` becomes `RunTiedChild`, `newShellChild` becomes `NewShellChild` (declared once per build-constraint file, as before), `runAtLowPriority` becomes `RunAtLowPriority`, `terminatingSignalSet` becomes `TerminatingSignals` and `defaultPipeWaitDelay` becomes `DefaultPipeWaitDelay`.
The hub's `language.rename_tools` is empty, so these are written in the moved file by hand, never as `Rename` pairs, and a grep shows no old name left outside `gatecli`'s own declaration below.
Every other member keeps its unexported name in `gaterun`.
`gatecli` keeps `defaultPipeWaitDelay`, now declared in `cli.go` as `gaterun.DefaultPipeWaitDelay`, so `Command` and the tests that name it are unchanged.
The callers switch to the exported names: `execution.runBuild` and `runInvocations` call `gaterun.NewShellChild` and `gaterun.RunTiedChild`,
`expandPackages` and `prebuildLym` call `gaterun.RunAtLowPriority`, and `catchTerminatingSignals` notifies on `gaterun.TerminatingSignals`.
`internal/gaterun/doc.go` states the package: the tier attempt's machinery that `lym gate test` and the farm server share, with the child section that `gatecli`'s doc held.
`gatecli`'s doc.go `# Child lifetime` section names `internal/gaterun` as where the tied child lives, and its rules stay word for word.
No behaviour changes, so the existing tier and build tests through `runTier` and `runBuild` cover the move, `tierrun_spawn_test.go` and `tierrun_memorycap_linux_test.go` included.

**ImpactSummary:** Moves three files into a new package; five gatecli call sites retarget, and no behaviour, message or test changes.
