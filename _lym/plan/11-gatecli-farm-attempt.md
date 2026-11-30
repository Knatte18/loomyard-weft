# Card 11 — gatecli-farm-attempt

**Create:**
- `plan:internal/gatecli#farmLease` -> `type farmLease interface`
- `plan:internal/gatecli#farmTree` -> `type farmTree interface`
- `plan:internal/gatecli#worktreeTree` -> `type worktreeTree struct`
- `plan:internal/gatecli#farmRunRequest` -> `func farmRunRequest(ctx context.Context, run tierRun, env []string, request testRequest, treeDir string, identity buildvcs.Identity) (farmwire.RunRequest, []string, string)`
- `plan:internal/gatecli#runFarmAttempt` -> `func runFarmAttempt(ctx context.Context, out io.Writer, run tierRun, env []string, request testRequest, lease farmLease, tree farmTree) tierResult`
- `plan:internal/gatecli#finishTierRun` -> `func finishTierRun(run tierRun, request testRequest, counter counter, end tierEnd, logBuffer *bytes.Buffer) tierResult`
- `plan:internal/gatecli#tierEnd` -> `type tierEnd struct`
- `plan:internal/gatecli#TestFarmRunRequest` -> `func TestFarmRunRequest(t *testing.T)`
- `plan:internal/gatecli#TestRunFarmAttempt` -> `func TestRunFarmAttempt(t *testing.T)`

**Edit:**
- `internal/gatecli#tierResult`
- `internal/gatecli#runTierCommands`
- `internal/gatecli#testRequest`

**Uses:**
- `internal/gatecli#tierTestTargets`
- `internal/gatecli#emptyTierFailure`
- `internal/gatecli#envOverrideLine`
- `internal/gatecli#trimpathLine`
- `internal/gitrepo#Repo.WriteWorktreeTar`
- `internal/gitrepo#Repo.ExcludePatterns`
- `internal/gitrepo#Repo.CurrentSHA`
- `internal/gitrepo#Repo.WorktreeChangedFiles`
- `internal/gateslot#FarmLease.Run`

**Intent:**
D12's caller end of a farm attempt: the caller renders, the farm runs, and the caller's counter reads the raw output and builds the record, the failures and the inputs of `runnerCrash` and `stoppedOnSlicePressure`.

`farmRunRequest` narrows `{test_targets}` with `tierTestTargets` and renders each invocation's command with `renderTierCommand` against the caller's own worktree, as `runInvocations` does.
It returns the caller's rendered commands for the record's `Command`, and a copy for the farm in which a tier `dir` inside `request.root` is rewritten under `treeDir`, and so is every env value naming a path under `request.root`.
It returns a reason to run locally, and no request, for a tier whose `dir` lies outside the worktree (D12); a `vstest` counter and a `results` tier never reach it, since card 12's route admits a `go-json` counter alone.
The request carries the env entries the command would get locally (the call's env with its run marker, the tier's env, `gateslot.WithTestCacheOff`), less `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`, so no farm command starts a user scope.
That sent env reaches the paired farm only, whose runner replaces the entries card 6 names, and D11 narrows it later.
A command carries no memory cap, since card 12 keeps a tier with `memory_mb` local.
The request also carries the guard settings from `request` (busy quit, memory quit, sample period, watching, memory guarding, pipe wait), the tier's timeout and the grace from `request.farmGrace`, the prebuild flag from `needsPrebuiltLym` with the tier's parallel, and `identity`'s revision and modified flag.
`testRequest` gains `farmGrace` and `farmSetup`, which production fills from one named constant each.

`runFarmAttempt` prints `envOverrideLine` and heads the log with it, as `runTierChecked` does for a local attempt.
It reads the identity and the exclude patterns from `tree`, sends the request and the tree through `lease`, and counts the output with the tier's counter into the log as `runTierCommands` does.
Its own deadline is the timeout plus twice `request.farmGrace` plus `request.farmSetup`, the setup allowance for the farm's unpack and `git init`, counted from the moment the tree function `lease.Run` calls returns, so the tree's send never eats into the run's time (D12).
It ends the attempt at that deadline, and such an attempt is no verdict.
A local reason from `farmRunRequest`, and a `Run` that returns an error before the run started, a failed tree send or a drain's refusal, return `fallback`, the cause, with no record: nothing ran, so card 12 runs the tier locally as for any pre-run failure (D17).
It maps the result onto `gaterun.Stops` (each guard kill with its slice-pressure flag, the process-cap line, the memory-cap line) and the exit code, takes `TimedOut` from the result's timeout flag, and finishes through `finishTierRun`, so the timeout line, the stop lines, the unfinished-tests line, the results-file lines and `emptyTierFailure` over the caller's own dirs come out exactly as locally (D12).
A result's stray line goes to stderr, the log and the causes and fails a passing run, as `runTierChecked` does locally; the caller takes no listing of its own for a farm attempt (D12).
An attempt with no result, with the low-free-space flag, or with a refusal from the farm returns `noVerdict` with a line naming the cause: its record's outcome is `no-verdict`, it lists no failed test, and the call never records it as a failed test (overview, D17).
The record's `Host` is the lease's farm machine, `TransferSec` the seconds the tree took to send, and `WallSec` spans the grant to the result, the transfer included (D18).

`finishTierRun` is the part of `runTierCommands` after its commands ran, taken out as is, with `tierEnd` holding the exit, commands, stops, whether the timeout fired, the timeout and the trimpath note that `trimpathLine` computes from the tier env; `finishTierRun` returns that note in `tierResult.trimpathNote`, so `report` prints it for a farm attempt too.
`runTierCommands` calls it, so a local run's record and log stay as they are.
`tierResult` gains `noVerdict` and `fallback`.
`farmLease` holds `Run`, `Answer` and `Release` as `gateslot.FarmLease` has them, and `farmTree` holds `Identity`, `Excludes` and `Write`; `worktreeTree` is the production `farmTree` over `gitrepo`'s `CurrentSHA`, `WorktreeChangedFiles`, `ExcludePatterns` and `WriteWorktreeTar`.

`TestFarmRunRequest` is tier0, over tier commands that hold no `{test_targets}` and a given identity, so it spawns nothing.
Rows: a tier dir inside the worktree is rewritten under the tree while the returned caller commands keep the caller's dir; an env value `X=<root>/a` becomes `X=<tree>/a` and one naming another path stays; `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS` in the call's env are absent from the request; a dir outside the worktree returns its local reason; a request with `watching` false sends the watchdog off; the identity's revision and modified flag reach the request.
`TestRunFarmAttempt` is tier0 over a fake `farmLease` that calls the tree function, writes recorded `go test -json` lines and returns a scripted result, and a fake `farmTree`.
Rows:
- passing output gives a passed record with the farm's host and transfer seconds, and a `WallSec` no shorter than the fake's scripted transfer and run;
- a tier env that overrides a session variable prints the env-override line and heads the log with it, and a tier env whose `GOFLAGS` holds `-trimpath` returns the trimpath note;
- a failing test is counted with its first line;
- a stray line fails a passing run;
- the timeout flag gives the tier timeout line and `TimedOut`;
- a slice-pressure kill with no failed test sets `slicePressure`;
- a 134 exit with no failing test reads as a `SIGABRT` runner crash through `runnerCrash`;
- no result, the low-free-space flag and a farm refusal each give `noVerdict` with no failed test;
- a fake whose `Run` blocks after the tree function returns, past a timeout of a few milliseconds, with `request.timeoutUnit`, `request.farmGrace` and `request.farmSetup` all shortened, returns `noVerdict` at the caller's deadline;
- a `farmTree` whose `Write` fails, and a fake whose `Run` returns a drain's refusal before the run started, each give `fallback` naming the cause and no record.
They add about 0.3 s to one tier0 run.

**ImpactSummary:** `runTierCommands` keeps its behaviour with its tail moved into `finishTierRun`, and `testRequest` gains the farm grace; the farm attempt is new and has no caller until card 12.
