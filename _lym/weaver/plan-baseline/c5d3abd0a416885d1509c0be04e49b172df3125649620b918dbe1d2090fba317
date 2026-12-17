# Card 4 — module-test-main

**Create:**
- `lymnet/go.sum`
- `plan:lymnet/internal/filelock#Lock` -> `type Lock struct`
- `plan:lymnet/internal/filelock#Acquire` -> `func Acquire(path string) (*Lock, error)`
- `plan:lymnet/internal/filelock#TryAcquire` -> `func TryAcquire(path string) (*Lock, bool, error)`
- `plan:lymnet/internal/filelock#AcquireShared` -> `func AcquireShared(path string) (*Lock, error)`
- `plan:lymnet/internal/filelock#Lock.Release` -> `func (l *Lock) Release() error`
- `plan:lymnet/internal/filelock_test#TestMain` -> `func TestMain(m *testing.M)`
- `plan:lymnet/internal/filelock_test#TestLocksExcludeEachOther` -> `func TestLocksExcludeEachOther(t *testing.T)`
- `plan:lymnet/internal/tempdir#Make` -> `func Make(base, pattern string) (string, error)`
- `plan:lymnet/internal/tempdir#NewRun` -> `func NewRun() (dir string, remove func() error, err error)`
- `plan:lymnet/internal/tempdir#openRoot` -> `func openRoot(systemTemp string) (string, error)`
- `plan:lymnet/internal/tempdir#sweep` -> `func sweep(root string, now time.Time)`
- `plan:lymnet/internal/tempdir#removeTree` -> `func removeTree(dir string) error`
- `plan:lymnet/internal/tempdir_test#TestMain` -> `func TestMain(m *testing.M)`
- `plan:lymnet/internal/tempdir#TestRunDirectories` -> `func TestRunDirectories(t *testing.T)`
- `plan:lymnet/testkit/testmain#Main` -> `func Main(m *testing.M) int`
- `plan:lymnet/testkit/testmain#run` -> `func run(stderr io.Writer, args []string, grace time.Duration, tests func() int) int`
- `plan:lymnet/testkit/testmain#setEnv` -> `func setEnv(dir string) error`
- `plan:lymnet/testkit/testmain#hermeticGitEnv` -> `func hermeticGitEnv(dir string) error`
- `plan:lymnet/testkit/testmain#killLeftovers` -> `func killLeftovers(stderr io.Writer, dir string, grace time.Duration) bool`
- `plan:lymnet/testkit/testmain#Run` -> `var Run = run`
- `plan:lymnet/testkit/testmain_test#TestMain` -> `func TestMain(m *testing.M)`
- `plan:lymnet/testkit/testmain_test#TestAPositionalArgumentRunsNoTest` -> `func TestAPositionalArgumentRunsNoTest(t *testing.T)`
- `plan:lymnet/testkit/testmain_test#TestTheRunIsCutOffFromTheOperatorsFiles` -> `func TestTheRunIsCutOffFromTheOperatorsFiles(t *testing.T)`
- `plan:lymnet/testkit/testmain_test#TestEveryTestPackageCallsTheTestMain` -> `func TestEveryTestPackageCallsTheTestMain(t *testing.T)`
- `plan:lymnet/testkit/testmain_test#testPackageFailures` -> `func testPackageFailures(root string) ([]string, error)`
- `plan:lymnet/testkit/testmain_test#TestALeftProcessFailsThePackage` -> `func TestALeftProcessFailsThePackage(t *testing.T)`

**Edit:**
- `lymnet/go.mod`

**After:**
- `1-module-and-tier-check`
- `3-scans-take-module-owners`

**Intent:** Give the module its test main, with the lock and temp directory owners the test main stands on.

**`filelock`** is the module's owner of advisory file locks, over `github.com/gofrs/flock` at the version the root `go.mod` requires.
`Acquire` blocks for an exclusive lock, `TryAcquire` reports false with no error when another holder has it,
and `AcquireShared` blocks for a shared one.
An error wraps its cause, so `errors.Is(err, fs.ErrNotExist)` still tells a missing directory.
The module writes no tracked tree, so `internal/lock`'s tracked-tree refusal has no counterpart; the package comment says so.

**`tempdir`** is the module's owner of temp directories.
`Make` creates a directory under the base the caller hands in and refuses an empty base,
which `os.MkdirTemp` would read as the bare system temp directory.
That refusal is a fail-loud wiring guard.
`NewRun` creates a locked run directory for a process with no base of its own, which is the test main:

- The root is `lymnet-<uid>` under the system temp directory, created with mode 0700.
  It is refused unless it is a real directory, and off Windows unless its mode is exactly 0700.
  The error names the path and the way forward: remove it, or make it the user's own directory of mode 0700.
  When the system temp directory is itself a run directory under such a root, `openRoot` returns that root,
  so a re-executed test binary works beside its parent and socket paths do not grow.
- A run directory is `r` and the random digits `os.MkdirTemp` draws, and holds `run.lock`, held until `remove`.
- `sweep` removes each `r` directory older than 10 minutes whose lock it can take, so a killed binary's directory goes at a later start.
  It touches no other entry and follows no link.
- `removeTree` gives every directory owner write permission first, so a test's read-only directories do not bar the removal.

**`testmain`** does what `tmuxkit.Main` does short of tmux.
`Main` calls `run` with the process's arguments, `os.Stderr`, a 2-second grace and `m.Run`.
`run` first refuses a positional first argument: it writes a line naming the words and returns 2, running no test and creating nothing.
It then takes a run directory from `tempdir.NewRun` and points `TMPDIR`, `GIT_CEILING_DIRECTORIES`, `XDG_STATE_HOME` and `XDG_CONFIG_HOME` at it,
with `TMP`, `TEMP` and `LOCALAPPDATA` on Windows, and unsets `LYM_STATE_HOME`.
A failure of either step is written to stderr and returns 1 with no test run.
`hermeticGitEnv` writes the neutral git config into the directory
and sets and unsets the variables `gitkit.HermeticGitEnv` does, its rule for an inherited `GIT_CONFIG_COUNT` list included.
After the tests, on Linux, `killLeftovers` waits up to the grace for each other process
whose working directory or executable in `/proc` is the directory or lies under it, or whose argument vector holds its path.
The path counts only when it ends there or a separator follows, so `r12` never matches a parallel binary's `r123`.
It kills what is left, names each on stderr and makes a passing run return 1.
Last, `run` removes the directory; a failed removal is named on stderr and changes no code.
An in-package test support file exposes `run` as `Run`.

Tests:

- `TestLocksExcludeEachOther` is `tier0`:
  an exclusive holder bars a second exclusive taker until its release,
  two shared holders coexist and bar an exclusive taker, and a lock in a missing directory fails with `fs.ErrNotExist`.
- `TestRunDirectories` is `tier0` and in package `tempdir`, and sets `TMPDIR`, so it is not parallel.
  That package's `TestMain` lies in `tempdir_test`, since `testmain` imports `tempdir` and an in-package file would close an import cycle.
  It asserts that a dead directory with a free lock and an old modification time is swept,
  that a held one, a fresh one and an unprefixed entry stay, that a root of mode 0755 is refused,
  that a run directory taken with `TMPDIR` inside another lies beside it, and that a read-only tree is removed.
- `TestAPositionalArgumentRunsNoTest` is `tier0` and calls `testmain.Run`.
- `TestTheRunIsCutOffFromTheOperatorsFiles` is `tier0` and reads the live environment its own binary runs in.
  The package's `TestMain` sets `LYM_STATE_HOME`, `XDG_STATE_HOME` and `GIT_CONFIG_GLOBAL` to stand-in operator paths before it calls `testmain.Main`.
  The test asserts that the temp, state and config variables and the git config file all lie in one run directory,
  that `LYM_STATE_HOME` is unset, and that the system git config is off and prompting refused.
  The hermetic git scan of `cmd/lym` takes a call of `testmain.Main` as proof of this, so it is checked here.
- `TestEveryTestPackageCallsTheTestMain` is `tier0`.
  `testPackageFailures` walks a module root for `_test.go` files, `testdata` left out.
  It fails a package none of whose files declares a `TestMain` calling `testmain.Main`,
  and a file that imports any path under `github.com/Knatte18/loomyard`, where the code that builds `lym` or starts tmux lives.
  One subtest runs it over the module, found as the nearest `go.mod` above the working directory;
  the other over fixture trees: a package with the call, one with none, one with a bare `TestMain` and one importing `internal/testkit/lymbin`.
- `TestALeftProcessFailsThePackage` is `tier1`, in a file of its own.
  It re-executes its own test binary with a role variable that `TestMain` reads before anything else.
  The role calls `testmain.Run` with a 1-millisecond grace over a function that starts `sleep 60` in the run directory.
  The test asserts exit 1, a stderr line naming the process, the process gone and the run directory removed.

The `tier0` tests add under 1 second to one `tier0` run.

**ImpactSummary:** lymnet/go.mod gains its first dependency at lym's version; no lym package changes.
