---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmwire/route_enforcement_test.go#TestFarmRunRoute
    summary: No test fails if DefaultMountSteps drops or misnames its owned copy of /etc/ssh/ssh_config.d, the production half of the fix
    fix: "In TestFarmRunRoute, beside the existing check that farmserve.DefaultMountSteps().Masks holds /run, add one assertion that farmserve.DefaultMountSteps().OwnedCopies holds the literal \"/etc/ssh/ssh_config.d\", with a t.Errorf naming the owner check ssh makes on its included config files. Add no new test function. Unverified: that the assertion fails once the entry is removed from DefaultMountSteps in internal/farmserve/launch.go."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/namespace_linux.go:27
    summary: The maskSize doc comment still says it sizes each empty tmpfs over a masked path, but coverWithOwnedCopy now also sizes the owned-copy tmpfs with it
    fix: "Reword the comment above maskSize to: \"maskSize is the size of each tmpfs the mount steps lay over a masked path or an owned copy, in the form the tmpfs mount option takes.\""
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/namespace_linux.go:124
    summary: coverWithOwnedCopy drops a subdirectory or an unreadable file without a word, and its tmpfs then hides the original, so a run's ssh can read a config that differs from the host's with nothing in the log
    fix: "In coverWithOwnedCopy, before each of the two continue statements in the entries loop, add a logger.Warn line naming the path and why it is left out of the copy: one for an entry that cannot be stated or is no regular file (with statErr when it is set), one for a file that cannot be read (with readErr). Keep skipping the entry; do not turn it into an error. logger is already imported in namespace_linux.go."
---

The change copies each regular file of `/etc/ssh/ssh_config.d` onto a tmpfs that the run's user owns, then remounts that tmpfs read-only.
This fixes the defect the board entry diagnoses.
I checked the mechanism on this machine, which runs OpenSSH 10.2p1:

- Plain `ssh -G` in a user namespace that maps only the caller's uid exits 255 with `Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf`, the board entry's error.
- The same namespace with a tmpfs over that directory holding a 0644 copy of the file exits 0.
- ssh checks the owner of included files only, never that of `/etc/ssh/ssh_config` itself, so copying the one included directory is enough.

The uid mapping in `internal/farmserve/launch_linux.go:26` maps the server's uid to itself.
The runner's init and the commands therefore share the uid that owns the copies.
The flag reaches the runner through `modeArgs` and `ParseRunnerArgs`, and the start probe takes the step too.
`readOnlyRemounts` remounts the new tmpfs read-only through `named`.
A copy directory under a mask is skipped as missing.
A failed write or chmod fails `RunInit` before any command runs.

### [MEDIUM] The default owned copy has no test

**Location:** `internal/farmwire/route_enforcement_test.go#TestFarmRunRoute`

**Issue:** Test servers replace the default mount steps with their own (`cmd/lymfarm/main.go:272`), so `TestRunnerNamespacesAndMounts` never runs `DefaultMountSteps().OwnedCopies`.
`TestFarmRunRoute` asserts only the `/run` mask.
`TestFarmPair` runs every ssh call through `isolatedSSH`, which passes `-F <empty file>` (`internal/gatecli/pair_integration_linux_test.go:451`), so it never reads the system config.
If the default entry were deleted, the farm failure would come back and no test would fail.

### [LOW] The maskSize doc comment no longer covers every use

**Location:** `internal/farmserve/namespace_linux.go:27`

**Issue:** The comment describes the constant as the size of each empty tmpfs laid over a masked path.
`coverWithOwnedCopy` (`namespace_linux.go:133`) also uses it for a tmpfs that is neither empty nor over a masked path.

### [LOW] Entries left out of an owned copy go unlogged

**Location:** `internal/farmserve/namespace_linux.go:124`

**Issue:** The two `continue` statements at `namespace_linux.go:124-129` leave out a subdirectory, a dangling link or an unreadable file without a log line, and the tmpfs hides the original.
The host's ssh refuses an unreadable included file, but the run's ssh never sees it.
A file included from a subdirectory disappears inside the run.
Skipping such an entry is a sound choice, since failing every farm run over it would be worse.
It should still leave a trace in the runner's log.

## Rejected

- code-correctness finding 1 (a symlinked or trailing-slash owned-copy dir leaves its tmpfs writable): the only inputs are the hard-coded default and the test flag, both clean absolute paths. The tmpfs would also sit in the run's own private mount namespace. This is a trusted internal caller.
- code-correctness finding 2 (an unlistable `/etc/ssh/ssh_config.d` takes every run down): failing loudly on an unreadable directory the step names is the intended behaviour, and that directory is world-readable on any distribution that ships it.
- The code-tests lens's note that the fix's link to `TestFarmPair` is unclear: the mechanism is confirmed above by driving ssh in a user namespace. Whether `TestFarmPair` itself passes in a farm run is for the verify gate to report, not this review.

## Focus departures

- "does it make `TestFarmPair` pass in a farm run, as the record's Where section expects, rather than only the new integration test?": no farm run was driven from this review. I reproduced the board entry's ssh failure and its cure in a local user namespace instead. Every `TestFarmPair` ssh call passes `-F` through `isolatedSSH`, a test helper that the base commit already had, so that test does not read the system config at HEAD. Whether it passes on the farm is left to the verify gate's farm run.
