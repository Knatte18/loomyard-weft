# Card 6 — lymfarm-runner-mode

**Create:**
- `plan:internal/farmserve#RunnerOptions` -> `type RunnerOptions struct`
- `plan:internal/farmserve#RunRunner` -> `func RunRunner(ctx context.Context, opts RunnerOptions) error`
- `plan:internal/farmserve#runEnvKey` -> `const runEnvKey = "LYMFARM_RUN"`
- `internal/farmserve/runner_integration_linux_test.go`

**Edit:**
- `cmd/lymfarm#main`
- `internal/farmserve_test#TestMain`
- `pattern/PATTERN-test-isolation.md`

**Extends:**
- `internal/farmserve/doc.go`

**Uses:**
- `internal/gaterun#RunAttempt`
- `internal/buildvcs#StampFlags`
- `internal/testkit/lymbin#BuildFarm`
- `internal/lymdirs#FarmGoCacheDirName`
- `internal/lymdirs#FarmGoModCacheDirName`
- `internal/gaterun#EnclosingGateEnv`
- `internal/gateslot#InheritEnv`

**Intent:**
D12's runner: the farm server starts its own binary in a runner mode per run, and the runner runs the attempt under gaterun's guards.
`lymfarm run <run directory>` is that mode; `main` dispatches it beside `serve`, an unknown mode still exits 2 naming both modes, and the package comment names both modes and their exit codes.
It reads the request from stdin, writes the commands' raw output and the guards' lines to stdout, and writes one `farmwire.RunResult` as JSON to file descriptor 3.
`main`'s run mode marks file descriptor 3 close-on-exec before `RunRunner` starts anything, since a descriptor inherited through `ExtraFiles` otherwise passes to every command and every process a command leaves behind.

Before anything else the run mode sets its own `HOME` to the run's `home` sibling and `TMPDIR` to the run's `tmp` sibling, so its first `lymtemp.Dir()` makes the `internal/lymtemp` root and run directory below `tmp` (D10); the runner is a fresh process, so no earlier lymtemp use has fixed the directory.
`RunRunner` takes the run directory and those two paths in `RunnerOptions`; it never sets its own process environment.
The RAM root is the run directory's parent.

A command's env is the env the request sends (card 11), with these entries replaced whatever the caller sent:
- `HOME` by the `home` sibling and `TMPDIR` by `lymtemp.Dir()`;
- `gateslot.InheritEnv` by the runner's slot;
- `GOCACHE` and `GOMODCACHE` by the RAM root's `lymdirs.FarmGoCacheDirName` and `lymdirs.FarmGoModCacheDirName` directories, so worktrees at different paths share the farm's build and module caches under `-trimpath`;
- `PATH` by the runner's own `PATH`, the one its prebuild finds `go` on;
- `GOENV` by `off`, so no go env file of the caller's session or of the farm sets a Go setting;
- `gaterun.EnclosingGateEnv` by the runner's own pid, so the process cap counts this run's processes alone;
- `runEnvKey` by the value the runner's own environment carries, which the server sets per run (card 7).
The prebuild's env holds the same `HOME`, `TMPDIR`, `PATH`, `GOENV`, `GOCACHE`, `GOMODCACHE` and `runEnvKey` entries, so the server's kill by that entry reaches the prebuild's own process group.

`RunRunner` decodes one `farmwire.RunRequest` from `opts.Input`, then keeps reading `opts.Input` in a goroutine and cancels the run's context once it reaches end of file, so the runner ends its process tree when its input closes (D12); RunAttempt's tied children die with the context.
A run whose input closed writes no result: its server has already cancelled it, and no result reads as no verdict.
It holds a one-slot `gateslot.Pool` whose Dir is the run's `pool` sibling, and its slot is the `gateslot.InheritEnv` value above, through `Lease.InheritEnv`.
A nested `lym gate test` on the farm finds its tree outside every hub, since the tree is a bare `git init`, so it runs unslotted from the tree's own gate config and reads no inherited slot; the farm run's own slot bounds it.
Before it prebuilds or runs any command, `RunRunner` looks `go` up on its own `PATH`; when it is absent it writes a result whose refusal names the missing `go` and the `PATH` searched, and runs nothing, so the run is no verdict whether or not the request asks a prebuild.
Otherwise it builds a `gaterun.Attempt` from the request: commands with their dirs and the env above, the guards from the sent settings with `Stderr` the output, the root being the run's `tree`, the timeout plus the grace (D12), and when the request asks for a prebuild, the go binary `go` from PATH, the tree as the build root, the request's parallel, the RAM root's `prebuilt` directory as store, the prebuild's env above, and `buildvcs.StampFlags` of the sent revision and modified flag.
The Go installation in `lymdirs.FarmGoDirName` is D8's, a later part; until then the runner finds `go` on PATH, and a farm without one refuses every run before anything runs, which comes back as no verdict (overview).
It writes the attempt's facts to `opts.Result`: exit code, each guard kill with its slice-pressure flag, the process-cap and memory-cap lines, whether the timeout fired, the stray line and timings; a refusal goes in the result's refusal field.
A request that does not decode is an error, and the runner exits 1 with no result, which the server reports as a run with no result.
Every tier shell starts in place, since no sent command carries a memory cap and the sent env names neither `XDG_RUNTIME_DIR` nor `DBUS_SESSION_BUS_ADDRESS` (card 11), and keeps its nice fallback; the D11 environment is farm-runner-seccomp-env's.

`PATTERN-test-isolation.md`'s Testkit bullet that names `lymbin.StartFarm` is rewritten: a test starts a farm server or its start script only through `lymbin.StartFarm`, while a farmserve test may start the runner mode `lymfarm run` from `lymbin.BuildFarm` itself or through the `runSession` under test, and ends it at cleanup.
`StartFarm` gives no file descriptor 3, so the runner test cannot go through it.

`runner_integration_linux_test.go` is tier1, in package `farmserve_test`; farmserve's `TestMain` gains `gitkit.HermeticGitEnv()` before `tmuxkit.Main`, since this test and card 7's run git.
It runs the built `lymfarm run` from `lymbin.BuildFarm` itself, as the rewritten bullet allows, with `runEnvKey`'s variable set in its environment, a run directory under a RAM root in `t.TempDir()` whose `tree` is a `gitkit` repository, a pipe as stdin, stdout captured and file descriptor 3 a pipe the test reads.
Rows:
- a request whose env sends `HOME`, `GOCACHE`, `PATH` and `LYM_GATE_TEST_PID` of other values has a command print the run's `home`, a path under its `tmp`, the RAM root's `gocache`, the runner's own `PATH`, the runner's pid and the run entry the test set, and one printing `$LYM_GATE_SLOT` shows a lock under its `pool`;
- two runs in two run directories under one RAM root, each building the same package of its tree with `go build -trimpath -x`, show the second build running no `compile` step, so it reused the first run's cache entries;
- a command starting more background processes than the process cap, with a short sample period, gives a result carrying the process-cap line;
- a command writing a file into the tree gives a result whose stray line names it;
- a command running `sleep 600` makes the runner exit once the test closes stdin, with nothing on file descriptor 3 and the sleep's pid gone;
- a failing command's exit code reaches the result;
- a request asking no prebuild, given to a runner whose `PATH` holds no `go`, gives a result whose refusal names the missing `go`, and its command, which would write a marker file, leaves none;
- stdin holding `{` and then closed makes the runner exit 1 with nothing on file descriptor 3.

**ImpactSummary:** a second mode of `cmd/lymfarm` and its entry in `internal/farmserve`, and the test-isolation rule's farm bullet; `serve` is unchanged and no other caller exists until card 7 starts runners.
