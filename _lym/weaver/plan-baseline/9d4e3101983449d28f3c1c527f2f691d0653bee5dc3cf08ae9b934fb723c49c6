# Card 4 — gaterun-attempt

**Create:**
- `plan:internal/gaterun#Attempt` -> `type Attempt struct`
- `plan:internal/gaterun#AttemptResult` -> `type AttemptResult struct`
- `plan:internal/gaterun#RunAttempt` -> `func RunAttempt(ctx context.Context, attempt Attempt, output io.Writer) AttemptResult`
- `internal/gaterun/attempt_integration_test.go`

**Edit:**
- `internal/gaterun#PrebuildLym` -> `func PrebuildLym(ctx context.Context, goBinary, root string, parallel int, storeDir string, pipeWait time.Duration, env []string, buildFlags []string) (bin string, cleanup func(), err error)`
- `internal/gatecli#runInvocations`
- `internal/gatecli#runTierCopies`

**Extends:**
- `internal/gaterun/doc.go`

**Uses:**
- `internal/gaterun#RunCommand`
- `internal/gaterun#UntrackedFiles`
- `internal/gaterun#StrayLine`

**Intent:**
D12's runner runs the rendered commands of one attempt under the guards through the same code a local attempt runs; this card adds that entry to `internal/gaterun`, the runner entry farm-runner-seccomp-env later gives its override set.

`PrebuildLym` gains `buildFlags`, put on the `go build` line after `-trimpath` and before `-o`; nil keeps today's build.
Its two callers, `runInvocations` and `runTierCopies`, pass nil.
The runner passes `buildvcs.StampFlags` of the caller's identity, so the prebuilt binary carries the caller's revision and modified flag.

`Attempt` holds the tier label, the commands as `[]Command` (each with its line, dir and env, its memory cap left unset, since a capped tier never goes to the farm, and `Output` left for RunAttempt to set), the `Guards`, the timeout, the root whose untracked files the stray check lists, and the prebuild settings: the go binary, the root to build `cmd/lym` from, the `-p` parallel, the store directory, the env and the build flags, with an empty root building nothing.
`RunAttempt`:
- lists the untracked files under the root before anything runs, with `UntrackedFiles`;
- prebuilds when asked, adding `gateslot.PrebuiltLymEnv=<bin>` to each command's env; it returns a result with a refusal line carrying the build's output when the build fails, and exit 1 with its timeout flag set, not a refusal, when its context ended the build, as `runInvocations` returns 1 on `ctx.Err()`;
- runs the prebuild and then the commands under one context bounded by the timeout, as a local tier does, the commands in order through `RunCommand` with `Output` and the guards' `Stderr` both `output`, and stops at the first non-zero exit, guard stop or ended context;
- returns `AttemptResult`: whether the shell started, the exit code (0, the command's own, `128+signal` for a crash signal as `lym gate test` reads it, or 1 once the timeout fired), the merged `Stops`, whether its timeout fired, the stray-file line from `StrayLine` once the commands ended, and the prebuild and command seconds.
A shell that could not start gives a refusal line naming the command's dir, as `runInvocations` words it.
On the farm no command carries a memory cap and a command's env names neither `XDG_RUNTIME_DIR` nor `DBUS_SESSION_BUS_ADDRESS`, so each starts in place and keeps the nice fallback `RunTiedChild` already has; nothing changes for that here.

`attempt_integration_test.go` is tier1 and drives `RunAttempt` with `sh` lines in a `gitkit` repository under `t.TempDir()`; gaterun's `TestMain` already sets the hermetic git environment.
Rows:
- two passing commands both run and exit 0 with their output in order;
- a failing first command stops the second, whose marker file never appears;
- a timeout of 200 ms over `sleep 30` returns with the timeout flag set and the sleep's process gone;
- `kill -ABRT $$` exits 134, the crash code `lym gate test` reads as a `SIGABRT` runner crash;
- a command writing a new file under the root yields the stray line naming it, while a file it writes beside the root does not;
- a command whose dir does not exist returns the start refusal;
- a root without `cmd/lym` and the prebuild asked builds nothing and runs the commands;
- a root whose `cmd/lym/main.go` does not compile, with the prebuild asked, returns the refusal carrying the build's output and runs no command;
- a root, a module of its own, whose `cmd/lym/main.go` prints a package variable `stamp`, prebuilt with the build flags `-ldflags=-X main.stamp=caller`, has a command running `"$LYM_PREBUILT_LYM"` print `caller`;
- a prebuild of a compiling `cmd/lym` under a timeout of 1 ms returns exit 1 with the timeout flag set and no refusal.

**ImpactSummary:** `PrebuildLym` gains one parameter that its two callers in `internal/gatecli` pass as nil; `RunAttempt` is new and has no caller until card 6.
