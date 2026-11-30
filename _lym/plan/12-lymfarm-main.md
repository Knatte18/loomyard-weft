# Card 12 — lymfarm-main

**Create:**
- `cmd/lymfarm/main.go`
- `plan:internal/testkit/lymbin#BuildFarm` -> `func BuildFarm(tb testing.TB) string`
- `internal/testkit/farmkit/doc.go`
- `plan:internal/testkit/farmkit#Install` -> `func Install(tb testing.TB, bin string) string`
- `plan:internal/testkit/farmkit#Start` -> `func Start(tb testing.TB, argv []string, stdin []byte, stderr io.Writer) *exec.Cmd`

**Edit:**
- `internal/testkit/lymbin/lymbin.go`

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
when `/dev/tty` opens, it first prints that a key closes the window and waits for one, so the shortcut's window stays readable, as D2 keeps it for a probe's failure.
Any other error exits 1.
The runner mode and `--probe` are later parts'; an unknown mode exits 2 naming `serve`.
The package comment states the program, its modes and that it is built with `CGO_ENABLED=0`.
`lymbin.BuildFarm` builds `./cmd/lymfarm` once per test binary with `CGO_ENABLED=0` and `-trimpath`, as the install step does, and returns the binary's path, for the tier1 tests of cards 13, 15 and 16.
It never reads `gateslot.PrebuiltLymEnv`, which names `lym` alone; `lymbin.go`'s package comment says the kit builds both programs.
`internal/testkit/farmkit` (new) is the Constraints' one way a test starts a farm server, Linux only:
`Install` copies a built `lymfarm` into a fresh temp install directory and returns the installed path;
`Start` starts argv, the installed server or a start script, in an unprivileged user and mount namespace mapped to the test's uid, through the `CLONE_NEWUSER` and `CLONE_NEWNS` clone flags, with stdin and stderr as given, logs the spawn through `internal/logger`, and at cleanup ends the process and checks that it exited.
A host that refuses an unprivileged user namespace fails the test naming the prerequisite.
`farmkit`'s doc says what it starts and why, and is imported by tier1 test files only.
No test of its own: the tier1 tests of cards 13, 15 and 16 run the binary through `farmkit`, the exits included.

**ImpactSummary:** Adds a program and a test kit, and one build function to lymbin, whose package comment widens; no production caller changes.
