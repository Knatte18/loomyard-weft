# Card 6 — module-spawn

**Create:**
- `plan:lymnet/spawn#SetLog` -> `func SetLog(log func(msg string, args ...any))`
- `plan:lymnet/spawn#Command` -> `func Command(ctx context.Context, program string, args ...string) *exec.Cmd`
- `plan:lymnet/spawn#Run` -> `func Run(cmd *exec.Cmd, what string) error`
- `plan:lymnet/spawn#IsBusy` -> `func IsBusy(err error) bool`
- `plan:lymnet/spawn_test#TestMain` -> `func TestMain(m *testing.M)`
- `plan:lymnet/spawn_test#TestRunLogsTheStartAndTheEnd` -> `func TestRunLogsTheStartAndTheEnd(t *testing.T)`

**Edit:**
- `cmd/lym#main`

**After:**
- `4-module-test-main`

**Intent:** Package `spawn` is the module's one owner of process starts and their logging.

`Command` returns an unstarted command bound to ctx.
A caller outside the module that starts it itself logs the start and the end, as callers of `peerengine.SSHCommand` do today.
Its doc comment says that a caller inside the module starts the command only through `spawn.Run`.
`Run` logs the start, runs the command, logs the end with its error, and returns the error `cmd.Run` gave unwrapped;
`what` names the process in both lines.
`SetLog` hands in the function the lines go to, held atomically; until it is called they go nowhere.
The package is public, since lym hands the function in.
`IsBusy` reports a start refused because the executable was open for writing, as `proc.IsSpawnBusy` does.

`cmd/lym`'s `main` calls `spawn.SetLog(logger.Info)` after the `tenter` dispatch and before the farm modes,
so every command and farm mode records the module's spawns in lym's trace as it does now.

The test is `tier1`, since it starts a process, and is not parallel, since it sets the process-wide log function.
It runs its own test binary with `-test.run=^$` and again with a positional argument,
which the module's test main refuses with exit 2 before it creates anything:
each run logs exactly a start line and an end line naming the program, and the second returns the `*exec.ExitError`.
It also asserts that `IsBusy` holds for a wrapped `syscall.ETXTBSY` and not for another error.

**ImpactSummary:** One added call in lym's entry point; no existing spawn changes its log line here.
