# Bound farm runs with a seccomp filter, core limit 1 and their own env

A farm run already ran in its own network, PID and mount namespaces.
This change closes the leaks those leave open.
A run can no longer open a vsock socket to the Windows host or write a core dump.
It sees only the environment the gate meant it to have, keeps every Go cache in the RAM root, and leaves no log on disk.

## What changes

- **Seccomp filter (`internal/farmserve`).** Before the first command, the runner's init sets `no_new_privs` and installs a seccomp filter on every thread (`SECCOMP_FILTER_FLAG_TSYNC`).
  Every process of the run inherits it.
  The filter refuses these with `EPERM`:
  - `socket()` with `AF_VSOCK`;
  - `io_uring_setup`;
  - every system call of a foreign ABI: another audit architecture, or the x32 bit on amd64.
  A `setrlimit` of `RLIMIT_CORE`, and a `prlimit64` that sets it with a null old limit, return 0 without running.
  A `prlimit64` that sets it and asks for the old limit fails with `EPERM`.
  So `ulimit -c 0` succeeds and leaves the limit at 1.
  The program is built by a small label-resolving BPF assembler in `sandbox_linux.go`.
  The native architecture comes from `sandbox_linux_amd64.go` and `sandbox_linux_arm64.go`.
  A failure to install the filter ends the runner before any command.
- **Core limit.** `farmserve.LimitCoreDumps` sets `RLIMIT_CORE` to 1, soft and hard.
  `lymfarm serve` calls it first, and the runner calls it again just before the filter.
  A limit of 1 rather than 0 because the kernel ignores 0 for a core dump piped to a helper, but aborts any dump at 1.
- **The runner's environment.** A command's environment now starts from a `PATH` of the found `go` binary's directory and the distribution's program directories, and the sent entries go on top.
  Over all of that comes the attempt's final override set:
  - it sets `HOME`, `XDG_CONFIG_HOME`/`XDG_CACHE_HOME`/`XDG_DATA_HOME`/`XDG_STATE_HOME` under it, `TMPDIR` and `GOTMPDIR` (the run's `lymtemp` directory) and `GOENV=off`;
  - it sets `GOCACHE` and `GOMODCACHE` in the RAM root, `GOPROXY=file://<GOMODCACHE>/cache/download`, `GOSUMDB=off`, `GOTOOLCHAIN=local` and `GOTELEMETRY=off`;
  - it sets the run marker `LYM_GATE_TEST_PID`, which is the runner's pid as its namespace sees it, and the run's own `LYM_GATE_SLOT`;
  - it removes `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`;
  - it appends `-mod=readonly` to `GOFLAGS`.
  A sent entry or a tier env entry for any of these is overridden.
- **Final override set (`internal/gaterun`).** `gaterun.FinalEnv` (`Set`, `Unset`, `GoFlags`) is the new exported override set.
  `Attempt.Final` applies it to every command's environment after the tier env, the test-cache-off `GOFLAGS` rewrite and the prebuilt-`lym` entry.
  It also applies to `BuildEnv` when that is set.
  With `Attempt.TierOnlyLogs`, the spawn lines of the prebuild's `go build` and of every tier command name the tier alone, with no directory, path or command line.
  The farm runner turns it on.
- **The caller's env (`internal/gatecli`).** A farm attempt's request now leaves out every env entry that the session's environment holds unchanged.
  What it sends is the hub env module's entries, the tier's entries and the entries the gate sets itself, such as `GOFLAGS`, the run marker and the build-server switches.
- **Logs in RAM.** Once the RAM root is mounted and swept, the server opens `lymdirs.FarmLogName` (`lymfarm.log`, mode 0600) in it.
  It sends its own log lines there and passes the file as each runner's standard error.
  A server with no RAM root keeps logging to its standard error.
  Command output still goes only to the run's output pipe.
- **PATTERN.** `PATTERN-gate-farm` joins `PATTERN.md`.
  Its check is `internal/farmwire/route_enforcement_test.go`, a tier0 test.
  It fails when a package outside the farm route imports `internal/farmwire`, or when the runner's default masks leave `/run` open.

## Design decisions

- **An unraisable hard core limit is kept.** A process without `CAP_SYS_RESOURCE` cannot raise its hard limit.
  A test runs the runner unprivileged under a gate shell whose `ulimit -c 0` set the hard limit to 0.
  There, `LimitCoreDumps` keeps 0 as both soft and hard instead of failing.
  The server and runner run as root outside tests, where raising to 1 always succeeds.
  The tier1 test therefore expects `1 1` when its own hard limit allows 1, and `0 0` otherwise.
  Under the gate it can only check the `0 0` case.
  The `prlimit64`-with-old-limit row still shows the filter's `RLIMIT_CORE` rule acting there.
- **A sent `PATH` wins over the base `PATH`.** The runner applies the sent entries after its base `PATH`, and `PATH` is not in the final set.
  Since the caller leaves out the session's own `PATH`, only a hub env or tier env `PATH` reaches the farm.
- **`XDG_RUNTIME_DIR` is removed, not redirected.** A command whose environment names it starts in a user-bus scope, which the farm has no bus for.
  The other `XDG_*` directories point under the run's `HOME`.
- **The caller still drops the session-bus variables.** That check stays, so neither side alone decides it.
- **No start probe yet.** No start probe exists in the server today.
  A farm whose kernel refuses the filter fails each run's runner before any command, and the caller records the run as having no verdict.
  It does not refuse to serve.
- **The module cache is not filled here.** `GOPROXY` points at the run's module cache download directory.
  Filling that cache is left to the change that sends modules to the farm.
  Until then a run that needs a module it lacks fails offline, which the loopback-only network namespace already forced.

## Tests

- `TestRunnerMode` (tier1, `internal/farmserve`) ran on this machine: 14 passed, 0 failed.
  - The environment row checks every variable above, with the tier env's `HOME`, `GOCACHE` and run marker sent and overridden.
    It also checks that a variable set only in the runner's own environment never reaches the command, and that `XDG_RUNTIME_DIR` is gone.
    It checks the runner's log too: the spawn line names `tier1` and neither the tree nor the command, and the log holds none of the command's output.
  - The new filter row runs a probe binary built from `testdata/seccompprobe` inside the run.
    It shows `AF_VSOCK`, `io_uring_setup`, a `prlimit64` that asks for the old core limit and (on amd64) an x32 call all refused with `EPERM`.
    It also shows `ulimit -c 0` exiting 0.
- `TestFinalEnvApply` (tier0, `internal/gaterun`) pins `Set`, `Unset` and the `GOFLAGS` append.
- `TestFarmRunRequest` (tier0, `internal/gatecli`) gains a session-only variable that is left out, and a variable the gate changed that is still sent.
- `TestFarmRunRoute` (tier0, `internal/farmwire`) is the `PATTERN-gate-farm` check.

## Merge danger

**Door:** two-way
**Blast radius:** farm
