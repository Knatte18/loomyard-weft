# Card 12 — lymfarm-main

**Create:**
- `cmd/lymfarm/main.go`
- `plan:internal/testkit/lymbin#BuildFarm` -> `func BuildFarm(tb testing.TB) string`
- `plan:internal/testkit/lymbin#InstallFarm` -> `func InstallFarm(tb testing.TB, bin string) string`
- `plan:internal/testkit/lymbin#StartFarm` -> `func StartFarm(tb testing.TB, argv []string, stdin []byte, stderr io.Writer) *exec.Cmd`

**Edit:**
- `internal/testkit/lymbin/lymbin.go`
- `PATTERN.md`
- `pattern/PATTERN-test-isolation.md`

**Uses:**
- `internal/farmserve#Run`
- `internal/farmserve#BuildID`
- `internal/farmserve#DefaultSlots`
- `internal/selfexec#FarmBinaryName`

**Intent:** Create the farm server program, `cmd/lymfarm` (new), its own binary and never a `lym` subcommand (D1).
It mounts no cobra tree; it parses its own arguments with `flag`.
Its serve mode, `lymfarm serve`, runs `farmserve.Run` with the directory of its own executable as the install directory (the Shared Decision), stdin as the pairing, `farmserve.BuildID` of its own executable, `internal/machinename`'s name, `farmserve.DefaultSlots(runtime.NumCPU())`, and a context that SIGINT and SIGTERM cancel.
It takes no flag that moves the install directory, so nothing beyond the binary's own place decides where its lock and pairings sit.
An `ErrRunning` prints the error, which names the running server's pid and the `kill` step, to stderr and exits 3;
when `/dev/tty` opens, it first prints that a key closes the window and waits for one, so the shortcut's window stays readable, as D2 keeps it for a probe's failure;
a process with no controlling terminal fails that open at once and exits without waiting.
Any other error exits 1.
The runner mode and `--probe` are later parts'; an unknown mode exits 2 naming `serve`.
The package comment states the program, its modes and that it is built with `CGO_ENABLED=0`.
`lymbin.BuildFarm` builds `./cmd/lymfarm` once per test binary with `CGO_ENABLED=0` and `-trimpath`, as the install step does, and returns the binary's path, for the tier1 tests of cards 13, 15 and 16.
It never reads `gateslot.PrebuiltLymEnv`, which names `lym` alone.
`lymbin` is also the Constraints' one way a test starts a farm server, Linux only, so no kit beyond the existing exempt ones spawns a process:
`InstallFarm` copies a built `lymfarm` into a fresh temp install directory and returns the installed path;
`StartFarm` starts argv, a built `lymfarm` or its start script, in an unprivileged user and mount namespace mapped to the test's uid, through the `CLONE_NEWUSER` and `CLONE_NEWNS` clone flags,
in a new session (`SysProcAttr.Setsid`) with stdin a pipe fed the given bytes and stderr as given, logs the spawn through `internal/logger`, and at cleanup ends the process and checks that it exited.
The new session leaves the process no controlling terminal, so its `/dev/tty` open fails at once even under a test run from a terminal;
card 13's exit-3 row and card 16's start-script rows rely on this, since a process holding the terminal would block on the key wait or stop on SIGTTIN.
A host that refuses an unprivileged user namespace fails the test naming the prerequisite.
`lymbin.go`'s package comment states the widened bound:
the `go build` of `./cmd/lym` and of `./cmd/lymfarm`, the built `lym` run under group kill, and the namespace start of a built `lymfarm` or its start script, ended at cleanup;
tier1 test files alone call the farm functions.
`PATTERN-test-isolation.md`'s `lymbin` exemption states the same bound, and the entry's overview line in `PATTERN.md` becomes exactly this line:

```markdown
- `PATTERN-test-isolation` — Testing package: hermetic git and `tmuxkit.Main`; shared support in one `internal/testkit/<kit>/`; a read-only or unreadable directory via `permkit.Chmod`; hub fixtures via `hubforge`; a farm server started only through `lymbin.StartFarm`. (test) — [background](pattern/PATTERN-test-isolation.md)
```

`internal/testkit/doc.go`'s exempt-kit sentence and `TestEnforcement_TestkitInvariant` already admit `lymbin`'s `os/exec` import and leave its bound to the package doc, so neither changes.
No test of its own: the tier1 tests of cards 13, 15 and 16 run the binary through `lymbin.StartFarm`, the exits included.

**ImpactSummary:** Adds a program and three farm functions to lymbin, whose package comment and PATTERN-test-isolation bound widen; no production caller changes.
