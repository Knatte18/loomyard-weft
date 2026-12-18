# Count the processes tests start and the polls they run

A test package's cost line counted every git process, the processes and tmux servers the test kits start,
and the time goroutines spend in `time.Sleep`.
Two things went uncounted:
a program a test started itself with `exec.Command` outside git,
and a poll that waited on a ticker or a timer in a `select`.
CPU time was their only measure.
This change counts both.

- New kit `internal/testkit/execkit`: `Command` and `CommandContext` return the same `*exec.Cmd` as `os/exec` and count one process each.
  They panic on git, whose processes the cost measurement already counts from git's trace events, so git would count twice.
  The kit joins the kits exempt from the testkit's `os/exec` import ban.
- New kit `internal/testkit/pollkit`: `Until(timeout, interval, done)` checks `done` until it holds or the timeout passes,
  and it waits in `time.Sleep`, which the sampler counts as sleep time.
- Test files across the repository now build their non-git commands through `execkit`:
  shells, `sleep`, tmux clients, the test binary re-run as a helper, `lym`, `go`, `dotnet`, `pwsh`.
  Their ticker and timer polls now run on `pollkit.Until`, and their bare `<-time.After(d)` pauses are now `time.Sleep(d)`.
- The tier0 purity scan bans the `execkit.Command` and `execkit.CommandContext` tokens as it bans the `os/exec` ones.
  The coverage spawn scan treats an `execkit` command of the program `go` as out of process, as it does the `os/exec` one.
  The spawn-observability allowlist admits `execkit.go` as test tooling.
- The hermetic-git allowlist drops the file entries and the `testmain`, `tmuxkit` and `tmuxrec` package entries.
  Their test files no longer carry a git-spawn token.
- The `costkit`, `testcost` and `testkit` docs, and the test-speed pattern and its `PATTERN.md` entry, now name the two kits and what stays uncounted.
- Each converted package's cost baselines are raised with a stated reason, since its process and sleep counts rise.

## Design decisions

- A command counts when `execkit` builds it, as the one process it starts.
  A test that builds a command and never starts it over-counts by one.
  That was judged rarer and cheaper than wrapping `*exec.Cmd`, which would have changed every call site's use of the command.
- `pollkit.Until` waits in `time.Sleep`, so the existing stack sampler counts the wait.
  An exact count added on top would have counted the same wait twice.
- The in-package tests of `internal/proc` keep `os/exec`.
  `execkit` imports `costkit`, which imports `proc`, so those tests cannot import the kit without an import cycle.
  They use unexported functions, so they cannot move to an external test package.
  `internal/proc` keeps its hermetic-git allowlist entry for the same reason.
- These waits stay as they are:
  - a timer in a `select` that fires only when a test fails;
  - a quiet window a test waits out to see nothing happen;
  - a ticker inside a fake or a stand-in for production code;
  - a loop with no deadline that stops on its own channel;
  - a poll loop that already waits in `time.Sleep`, which is already counted.

  The `costkit` doc names the uncounted cases.
- The network module's tests cannot import `internal/` kits, and the research-study tests under `docs/research` were left as they are.
  Both keep `os/exec`.

## To check by hand

- No test of the converted packages was run here.
  `go vet` passed on every changed package on Linux.
  `GOOS=windows go vet` could not check `cmd/lym`, `internal/webstercli` or `internal/shedverbs`:
  it stops first on a cgo dependency that needs a C toolchain.
  It could not check `internal/reedcli` or `internal/reedengine` either:
  it stops on helpers defined in files that are not built on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** tests
