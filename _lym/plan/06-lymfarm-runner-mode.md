# Card 6 — lymfarm-runner-mode

**Create:**
- `plan:internal/farmserve#RunnerOptions` -> `type RunnerOptions struct`
- `plan:internal/farmserve#RunRunner` -> `func RunRunner(ctx context.Context, opts RunnerOptions) error`
- `internal/farmserve/runner_integration_test.go`

**Edit:**
- `cmd/lymfarm#main`
- `internal/farmserve_test#TestMain`

**Extends:**
- `internal/farmserve/doc.go`

**Uses:**
- `internal/gaterun#RunAttempt`
- `internal/buildvcs#StampFlags`
- `internal/testkit/lymbin#BuildFarm`

**Intent:**
D12's runner: the farm server starts its own binary in a runner mode per run, and the runner runs the attempt under gaterun's guards.
`lymfarm run <run directory>` is that mode; `main` dispatches it beside `serve`, an unknown mode still exits 2 naming both modes, and the package comment names both modes and their exit codes.
It reads the request from stdin, writes the commands' raw output and the guards' lines to stdout, and writes one `farmwire.RunResult` as JSON to file descriptor 3.

Before anything else the run mode sets its own `HOME` to the run's `home` sibling and `TMPDIR` to the run's `tmp` sibling, so its first `lymtemp.Dir()` makes the `internal/lymtemp` root and run directory below `tmp` (D10); the runner is a fresh process, so no earlier lymtemp use has fixed the directory.
`RunRunner` takes the run directory and those two paths in `RunnerOptions` and sets `HOME` to the `home` sibling and `TMPDIR` to `lymtemp.Dir()` in every command's env; it never sets its own process environment.

`RunRunner` decodes one `farmwire.RunRequest` from `opts.Input`, then keeps reading `opts.Input` in a goroutine and cancels the run's context once it reaches end of file, so the runner ends its process tree when its input closes (D12); RunAttempt's tied children die with the context.
A run whose input closed writes no result: its server has already cancelled it, and no result reads as no verdict.
It holds a one-slot `gateslot.Pool` whose Dir is the run's `pool` sibling, and sets `gateslot.InheritEnv` in every command's env to its slot through `Lease.InheritEnv`, so a nested `lym gate test` inherits a slot as it does locally (D12).
It builds a `gaterun.Attempt` from the request: commands with their dirs and env as sent, the guards from the sent settings with `Stderr` the output, the root being the run's `tree`, the timeout plus the grace (D12), and when the request asks for a prebuild, the go binary `go` from PATH, the tree as the build root, the request's parallel, the RAM root's `prebuilt` directory as store, and `buildvcs.StampFlags` of the sent revision and modified flag.
The Go installation in `lymdirs.FarmGoDirName` is D8's, a later part; until then the runner finds `go` on PATH, and a farm without one fails the prebuild, which comes back as a refusal and so as no verdict (overview).
It writes the attempt's facts to `opts.Result`: exit code, each guard kill with its slice-pressure flag, the process-cap and memory-cap lines, whether the timeout fired, the stray line and timings; a refusal goes in the result's refusal field.
A request that does not decode is an error, and the runner exits 1 with no result, which the server reports as a run with no result.
A tier shell's scope finds no systemd scope starter inside the runner and keeps its nice fallback; the D11 environment is farm-runner-seccomp-env's, so the runner passes its own environment on beside HOME, TMPDIR and the slot.

`runner_integration_test.go` is tier1, in package `farmserve_test`; farmserve's `TestMain` gains `gitkit.HermeticGitEnv()` before `tmuxkit.Main`, since this test and card 7's run git.
It runs the built `lymfarm run` from `lymbin.BuildFarm`, so the runner's process environment is its own, with a run directory under `t.TempDir()` whose `tree` is a `gitkit` repository, a pipe as stdin, stdout captured and file descriptor 3 a pipe the test reads.
Rows:
- a command printing `$HOME` and `$TMPDIR` shows the run's `home` and a path under its `tmp`, and one printing `$LYM_GATE_SLOT` shows a lock under its `pool`;
- a command writing a file into the tree gives a result whose stray line names it;
- a command running `sleep 600` makes the runner exit once the test closes stdin, with nothing on file descriptor 3 and the sleep's pid gone;
- a failing command's exit code reaches the result;
- stdin holding `{` and then closed makes the runner exit 1 with nothing on file descriptor 3.

**ImpactSummary:** a second mode of `cmd/lymfarm` and its entry in `internal/farmserve`; `serve` is unchanged and no other caller exists until card 7 starts runners.
