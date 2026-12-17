# Card 2 — spawn-lifecycle

**Create:**
- `lymnet/spawn/children_linux.go`
- `lymnet/spawn/children_other.go`
- `plan:lymnet/spawn#Start` -> `func Start(cmd *exec.Cmd, what string) error`
- `plan:lymnet/spawn#Wait` -> `func Wait(cmd *exec.Cmd, what string) error`
- `plan:lymnet/spawn#Output` -> `func Output(cmd *exec.Cmd, what string) ([]byte, error)`
- `plan:lymnet/spawn#Reap` -> `func Reap(cmd *exec.Cmd, what string)`
- `plan:lymnet/spawn#Detach` -> `func Detach(cmd *exec.Cmd)`
- `plan:lymnet/spawn#StartTime` -> `func StartTime(pid int) (string, bool)`
- `plan:lymnet/spawn#AdoptChildren` -> `func AdoptChildren() ([]int, error)`
- `plan:lymnet/spawn_test#TestAStartedChildIsWaitedOnOrAdopted` -> `func TestAStartedChildIsWaitedOnOrAdopted(t *testing.T)`

**Edit:**
- `lymnet/spawn#Command`
- `cmd/lym#bannedTokens`
- `pattern/PATTERN-test-speed.md`

**Uses:**
- `lymnet/spawn_test#TestRunLogsTheStartAndTheEnd`
- `internal/proc#StartTime`
- `internal/proc#Detach`
- `internal/proc#Reap`
- `internal/proc#ReapInheritedChildren`

**Intent:** Give the module's one owner of process starts what the farm's code needs beyond `Run`, since that code cannot import `internal/proc`.

- `Start` starts `cmd` and logs the start, with its pid, or the failure; `Wait` waits on it and logs the end.
  Both return the error of the `exec.Cmd` call unwrapped, so `errors.As` on `*exec.ExitError` and `IsBusy` keep working.
- `Output` is `Run` with the standard output returned; it treats `exec.ErrWaitDelay` as `cmd.Output` does and returns it.
- `Reap` waits in the background and logs the end, for a child its starter never waits on.
- `Detach` makes the child lead a session of its own, `AdoptChildren` waits in the background on every child the process has and returns their pids,
  and `StartTime` returns the kernel's start time of a process from `/proc/<pid>/stat`, and false for a process that is gone.
  Each states the same rule as the function of `internal/proc` the Uses name.
- `children_linux.go` holds the bodies of `Detach`, `AdoptChildren` and `StartTime`.
  `children_other.go` (`//go:build !linux`) sets nothing, adopts none and reports false, since the farm side runs on Linux alone.
- `Command`'s doc comment now says that a caller inside the module starts the command only through `Run`, `Output` or `Start`.

`bannedTokens` and the list in `PATTERN-test-speed.md` gain `spawn.Start` and `spawn.Output`, so no `tier0` file starts a process through them.

`lymnet/spawn/spawn.go` stays the one file of the module that calls `exec.CommandContext`.

`TestAStartedChildIsWaitedOnOrAdopted` is one tier1 test in `spawn_test.go`, whose tests are tier1 already.
It starts the test binary twice under the role `testmain` refuses, so each child ends with exit 2.
It finds that `StartTime` names the same value twice for a live child and reports false once that child was waited on,
that `Wait` returns the exit code, and that `AdoptChildren` returns the pid of a child nothing waited on.
It sets no log function, so it runs in parallel.

**ImpactSummary:** Additive; `Command`'s doc comment changes, and the tier guard bans two more names that no test uses yet.
