# Cut the import closure every test binary links through the tmux kit

Every test package's `TestMain` called `tmuxkit.Main`.
So every test binary linked tmuxkit's production imports, and through them twelve more packages under `internal/`.
A change to any of those 13 packages reached every tested package in the import graph, whether or not its tests used tmux.
`internal/lymdirs` alone, one of the 13, was touched by 69 of the 698 landings since 2026-12-01.

## What changes

- **`internal/testkit/testmain`, a new leaf kit, is the entry point.**
  `testmain.Main` holds everything the old `tmuxkit.Main` did: the run directory, the environment, the end-of-package socket check, the sweep and leftover scan, the shared-temp `.git` watch and the re-exec guard.
  The read-only `/proc` probes, `KillPushersOnCleanup` and `BindStaleSocket` move with it, since none of them starts a tmux server.
  It exports `RegisterKey`, `Registered` and `KillServer`, which tmuxkit builds on.
  Its imports are `lymtemp`, `proc`, `fswatch`, `costkit` and `tiergate`, and their own closure adds only `lock/oslock` and `testcost`.
  None of these reaches `lymdirs`, `logger`, `lymcwd`, `fsx`, `dotgit`, `weftname` or `agentname`.
- **`internal/testkit/tmuxkit` keeps the hermetic tmux servers.**
  It keeps `Socket`, `KillOnCleanup`, `PackageServer`, `ConfigText` and `ServerEnviron`.
  Only test packages that start a tmux server import it, directly or through a test-support kit.
- **Every `TestMain` calls `testmain.Main`.**
  The tests that used the probes, the pusher kill or the stale socket now call them on `testmain`.
- **`lymtemp` takes its run lock without lym's directory names.**
  The flock primitives of `internal/lock` move to a new `internal/lock/oslock`, which imports only `gofrs/flock`.
  `lock` wraps each one with its refusal of a lock file in a tracked tree, so `lock.FileLock` is now an alias of `oslock.Lock` and no caller of `lock` changes.
  `lymtemp` locks its run directory through `oslock`, since that directory lies in the system temp directory and never in a checkout.
- **`fswatch` no longer imports the logger.**
  It drops an fsnotify error after the watch opens instead of logging it at debug level.
- **The kit's finding lines open with `testmain:`.**
  The leaked-process, machine-finding and removal lines the test-log reader in `internal/gateslot` recognises change their prefix to match.
- **The guards follow the split.**
  - The tmux isolation guard requires `testmain.Main`.
    It is renamed `TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain`.
  - A tmux spawn is now every `tmuxkit` export plus `testmain.KillServer`.
    The ten tier purity allowlist entries that admitted the probes, the pusher kill and `BindStaleSocket` as spawn-free are gone.
  - The testkit invariant exempts `testmain` from the `os/exec` ban and lets only `tmuxkit` import it.
  - `TestEnforcement_TestmainClosureReachesNoDirectoryNames` holds each package of testmain's closure to a closed import set.
    `lymtemp` and `fswatch` keep their own leaf tests.

## Reach before and after

Each figure counts the test binaries that link the package, read from `go list -test -deps` over the module on Linux.
Before is `b9ef024ac` (269 test binaries).
After is this branch (270: the new `testmain` package adds one).

| Package | Before | After |
|---|---|---|
| `internal/agentname` | 269 | 130 |
| `internal/dotgit` | 269 | 210 |
| `internal/fswatch` | 269 | 270 |
| `internal/fsx` | 269 | 204 |
| `internal/lock` | 269 | 171 |
| `internal/logger` | 269 | 203 |
| `internal/lymcwd` | 269 | 210 |
| `internal/lymdirs` | 269 | 220 |
| `internal/lymtemp` | 269 | 270 |
| `internal/proc` | 269 | 270 |
| `internal/weftname` | 269 | 215 |
| `internal/testkit/tiergate` | 269 | 270 |
| `internal/testkit/tmuxkit` | 269 | 16 |

The after figures for `lymdirs`, `logger` and the others are the test binaries whose own code imports them, since the entry point no longer does.
`fswatch`, `lymtemp`, `proc` and `tiergate` still reach every binary: the entry point needs them, and every test calls `tiergate.Require` anyway.
A change to `internal/lock` outside `oslock`, such as its tracked-lock paths, now reaches 171 binaries instead of all of them.

## Design decisions

- **A split of `lock` over a move of the directory names.**
  `lock`'s tracked-tree refusal reads four names from `lymdirs`, and only `lymdirs` may name those directories.
  Moving the flock calls into `oslock` keeps that rule and drops both `lock` and `fsx` from the entry point's closure.
  Moving the names into a smaller package would have kept both.
- **`fswatch`'s debug log of fsnotify errors is dropped.**
  Keeping it would put `logger`, and through it `lymdirs` and `lymcwd`, back into every test binary.
  The line was logged at debug level and changed no caller's behaviour.
- **The finding prefix follows the package name.**
  A log written by a test binary of this change and read by a `lym` built before it misses the leaked-process and machine-finding lines.
  It then reports such a package as failed instead of rerunning it.
  The window closes once both sides are rebuilt from the same commit.
- **The sweep test starts its second server itself.**
  `testmain`'s own tests cannot import `tmuxkit`, so the server outside the swept directory starts with `tmux -f /dev/null` on a key the test registers and kills through `testmain`.
- **`Registered` is a test-only export of a test-support package.**
  `tmuxkit`'s `PackageServer` test used to read the kit's registry map directly, and now asks `testmain.Registered`.
- **No test is cut.**
  Every test of the old kit runs unchanged in `testmain` or `tmuxkit`, and the tests that start tmux still start a real tmux server.
- **The limit of the import graph stays.**
  A test package can still break on a change the cut graph no longer links to it, as the gate-time study's section 4.A states.
  A whole-tree run still catches such a break.
- **`internal/testkit/lymbin`'s measured cost depends on the machine, not on this change.**
  Where `go build` stamps version-control info, the package's three builds of `./cmd/lym` start 12 git processes, giving 20 processes and 12 git calls.
  Where it does not, the same tests count 8 and 0.
  Runs of unrelated branches show the same split, and this branch changes only the package's `TestMain` entry point.
- **The run times of `internal/battencli`, `internal/loomcli` and `internal/farmlive` depend on load, not on this change.**
  Each changes only its `TestMain` entry point here.
  `battencli` and `loomcli` take 66s and 70s on an unrelated branch too.
  `farmlive`'s slowest test, `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn`, takes 42s to 46s on this branch on a quiet machine and 71s on a busy one.
- The study's preamble and index entry record that its section 5.3 is acted on.

## Merge danger

**Door:** two-way
**Blast radius:** tests
