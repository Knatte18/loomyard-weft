---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/runsession_integration_linux_test.go#processesWhere
    summary: "The diff adds the same /proc/[0-9]*/cmdline scan twice, as farmkit.ProcessesNaming and as farmserve's own processesWhere, against PATTERN-test-isolation's rule that shared test support lives once in a kit and is never duplicated per package."
    fix: "In internal/testkit/farmkit/farmkit.go add an exported ProcessesWhere(t testing.TB, holds func(argv []string) bool) []int that holds the /proc scan now in processesWhere (split cmdline on NUL after trimming the trailing NUL, skip unreadable or empty entries). Rewrite ProcessesNaming as a call to it with a predicate that reports whether strings.Join(argv, \"\\x00\") contains marker. Delete processesWhere from internal/farmserve/runsession_integration_linux_test.go and call farmkit.ProcessesWhere at its call sites there and in checkHeldUnpackLetsACancelThrough and checkLostClientsRunEndsBeforeTheNextGrant (the file is package farmserve and namespace_integration_linux_test.go in the same package already imports farmkit). In internal/farmserve/export_linux_test.go drop the ProcessesWhere alias and have runner_integration_linux_test.go call farmkit.ProcessesWhere directly."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/namespace_linux.go#reapUntil
    summary: "RunInit starts the commands process and waits for it through a raw syscall.Wait4(-1) loop, never cmd.Wait or proc.Reap, which PATTERN-child-processes names as the only ways a starter waits; no commit of the range carries a Pattern-Departure trailer for it."
    fix: "Keep the wait4(-1) loop, since the record asks the init to reap every orphan of its namespace and a cmd.Wait beside it would lose statuses to that loop. Make the fix commit carry the trailer 'Pattern-Departure: PATTERN-child-processes' followed by the reason: the runner is its PID namespace's init and must reap every orphan with wait4(-1), which steals the status cmd.Wait would read, so the init waits for the commands process through that loop. Add one line to reapUntil's doc comment saying it is the commands process's only wait."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmrun_integration_linux_test.go:370
    summary: "Loosened check with no Loosened-Check trailer: the farmlisten and gatecli tests that used 'exec sleep 600' and checked that pid now run 'sleep 600' unexec'd and check farmkit.ProcessesNaming(pidFile), which matches only the wrapping shell, so a sleep that outlives its shell passes 'the run's command ends'."
    fix: "In internal/gatecli/farmrun_integration_linux_test.go (TestFarmRunStalledClientIsCancelled and TestFarmRunOfALostListenerIsEndedAndRemoved) and internal/farmlisten/socket_integration_linux_test.go (the Release row of TestSocketWithAFarm), replace the trailing 'sleep 600' of each command with \"exec tail -f '\"+pidFile+\"'\", so the long-lived process is the command's own pid and its argv carries the marker ProcessesNaming looks for. Unverified: that each test still fails once the runner's namespace end is broken."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: cmd/lymfarm/main.go#serveCommand
    summary: "The -test-shared-userns flag, Options.SharedUserNamespace and launch.sharedUserNamespace force the shared-user-namespace fallback for every gatecli farm test, while the record allows that fallback only when the kernel refuses the nested namespace, so those tests no longer run the nested mode and their commands hold the server namespace's capabilities."
    fix: "Two choices. Keep the flag: that needs the parent's ruling that the record covers a forced fallback for the gatecli rig's low-free-space rows, whose run resizes the RAM root (internal/gatecli/farmattempt_integration_linux_test.go:49). Or drop the flag, the SharedUserNamespace option and field and the rig's argument, and move the resize out of the run into a helper the test starts in the server's user and mount namespaces (joined through /proc/<server pid>/ns/user and ns/mnt); unverified that the test process may join them."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/serve.go#prepareInstallDirs
    summary: "In production the commands process execs the server binary through /proc/self/exe after dropping to the run user, which needs the binary's execute bit for others; nothing sets it, so a 0700 binary fails every run at its start."
    fix: "Pass opts.RunnerBinary to prepareInstallDirs and chmod it to 0o755 there, warning on failure as the install directory's chmod does; the install directory's mode 0700 still keeps every path to it root's alone, and the /proc/self/exe link skips the directory's search check. Unverified: the mode with which the farm side installs the binary, since its install lies outside this diff."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/ramroot.go#ownSharedDirs
    summary: "ownSharedDirs chowns only the top-level prebuilt, gocache and gomodcache directories, while sweep keeps their contents and mountTmpfs keeps an already-mounted root, so content left by an earlier server whose runs ran as root stays root-owned and the run user cannot write into it."
    fix: "In ownSharedDirs, after MkdirAll, walk each shared directory with filepath.WalkDir and os.Lchown every entry to r.owner, as runDir.own does, joining every error."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/namespace_linux.go#readOnlyRemounts
    summary: "No test pins the mount walk's skip rules (below a mask, covered by a later entry, already read-only, a memory type the injected set does not name, an injected memory-type path kept) or parseMountTable's octal unescape; only whatever the host's real table holds is exercised."
    fix: "Add a tier0 table-driven test in package farmserve (internal/farmserve/namespace_linux_test.go, tiergate.Require(t, 0)) that feeds parseMountTable a mount table text and readOnlyRemounts a MountSteps, and asserts the exact list of remount targets: one row per skip rule, one row with an injected tmpfs path, and one row whose mount point holds \\040. Take the lines from a recording of a real /proc/mounts, noting its source, date and kernel beside it, cut to the lines each row needs."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/runsession.go#startRunner
    summary: "The fallback to the server's user namespace fires on any start error of the nested attempt, such as a missing runner binary or a pipe failure, and logs it as a refused user namespace."
    fix: "Retry with start(false) only when the nested start's error is errors.Is(err, syscall.EPERM), errors.Is(err, syscall.ENOSPC) or errors.Is(err, syscall.EINVAL), the errors a refused clone with CLONE_NEWUSER returns; return any other error as it is."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/runsession.go#startRunner
    summary: "No test reaches the retry after a refused nested user namespace; the gatecli rig selects the shared namespace up front, so the refuse-then-retry branch and the reuse of resultWriter on the second start never run."
    fix: "Add a row to TestRunSession in internal/farmserve/runsession_integration_linux_test.go that starts its session inside a user namespace whose nested user namespaces are refused (user.max_user_namespaces 0 in it) and asserts the run gives its result. Unverified: that the test can lower that limit in a user namespace it made."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/serve.go#prepareRAMRoot
    summary: "A run-user failure on a server already running as root logs the way forward meant for a missing root, and when the mount or the run user fails prepareInstallDirs never runs, leaving the install directory's mode as it was though D11 makes it root-only whatever the RAM root does."
    fix: "Call prepareInstallDirs from Run before prepareRAMRoot whenever opts.NonRoot is false, and give the run-user failure a warning of its own that names useradd or the lookup and the way forward of creating the run user by hand."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/namespace_linux.go#remountFlags
    summary: "The kept-flag set omits nosymfollow, so the bind remount clears it on any mount that had it, against D11's 'keeping each mount's other flags'."
    fix: "Add \"nosymfollow\": unix.MS_NOSYMFOLLOW to the kept map in remountFlags; golang.org/x/sys/unix, already imported by the file, defines it."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/runner_integration_linux_test.go#TestRunnerMode
    summary: "No row shows the init reaping an orphan; a reapUntil that waited for the commands pid alone would pass every test."
    fix: "Add a TestRunnerMode row whose command leaves an orphan that exits, such as \"sh -c 'true &'; sleep 1; grep -l '^State:.*Z' /proc/[0-9]*/status\", and assert the output names no zombie."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/namespace_integration_linux_test.go#TestRunnerNamespacesAndMounts
    summary: "The disk row checks the package directory's mount, which pins the bind remount of / only when the repository lies on the root mount; nothing asserts that / itself is read-only."
    fix: "Add a command line that prints the options of the last / entry of /proc/mounts as root=<options>, and assert that the options' first field is ro."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/ramroot.go#own
    summary: "Root-mode preparation has no test, though parts of it need no root: runDir.own's no-follow walk and prepareInstallDirs's chmod of the install directory."
    fix: "Add a tier1 test in package farmserve that lays a run directory holding a symlink to a file outside it, calls own with the test's own uid and gid, and asserts the outside file's ownership and the link's own lstat are unchanged; and one that calls prepareInstallDirs on a temp directory of mode 0755 and asserts mode 0700 after it, accepting the Go directory's warning."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymdirs/dirs.go:239
    summary: "The new FarmGoDir doc and the existing FarmGoDirName doc both describe the Go directory on the farm machine that holds the Go a run uses, and FarmGoDirName has no Go reader."
    fix: "site not found — find what FarmGoDirName names (it has no reader in Go code). If it names the same directory as FarmGoDir, delete it; otherwise reword its doc to name the directory it is the name of, so no two constants claim one directory."
---

The diff builds what the board entry asks for.
The runner starts in network, PID and mount namespaces, with `CLONE_NEWNS` passed through `Unshareflags`.
It takes the mount steps in D11's order, drops to the run user with no supplementary group, and reaps as init.
A cancelled or lost run ends by killing that init.
The D14 tier1 acceptance test closes the client's socket (`FarmLease.Release` is `conn.Close`).
It shows the runner and a stray `setsid` process gone before the slot is granted again.

The blocking findings concern repository rules: a duplicated test probe, and a departure from the reap rule that no trailer records.
The medium findings are:
- a loosened test check;
- an unlicensed test flag;
- two production gaps in root mode that no test can reach;
- the walk's skip rules, which no test pins.

### [BLOCKING] Duplicated /proc scan across farmkit and farmserve's tests
**Location:** internal/farmserve/runsession_integration_linux_test.go#processesWhere
**Issue:** The diff adds `farmkit.ProcessesNaming` and a per-package `processesWhere` with the same `/proc/[0-9]*/cmdline` scan.
PATTERN-test-isolation's Testkit section keeps shared support in one kit, never duplicated per package.
The farmserve tests already import farmkit.

### [BLOCKING] The init's wait4(-1) reap departs from PATTERN-child-processes without a trailer
**Location:** internal/farmserve/namespace_linux.go#reapUntil
**Issue:** `RunInit` waits for the commands process only through `syscall.Wait4(-1)`.
The reap rule names `cmd.Wait` or `proc.Reap`.
The departure is sound, since the record asks the init to reap every orphan, but no `Pattern-Departure:` trailer records it.

### [MEDIUM] Process-end checks in the farmlisten and gatecli tests now match only the wrapping shell
**Location:** internal/gatecli/farmrun_integration_linux_test.go:370
**Issue:** At the review base each command ran `exec sleep 600`, and the test checked that sleep's pid.
Now the command is `echo up > pidFile; sleep 600`, and the check matches argv holding the pid file's path.
Only the shell's argv holds it, so a surviving sleep passes.
No `Loosened-Check:` trailer names the change.

### [MEDIUM] The -test-shared-userns flag forces the fallback the record allows only on refusal
**Location:** cmd/lymfarm/main.go#serveCommand
**Issue:** The record's Constraints allow the runner to use the server's user namespace only "when it is refused".
The new flag forces that path for every gatecli farm test, so those runs never use the nested namespace.
Their commands hold the server namespace's ambient capabilities over the RAM root.
The summary states the flag, but the record does not license it.

### [MEDIUM] The run user's exec of the server binary needs an execute bit nothing sets
**Location:** internal/farmserve/serve.go#prepareInstallDirs
**Issue:** `RunInit` starts `/proc/self/exe commands` with the run user's credential.
The magic link skips the 0700 install directory's search check, but the kernel still checks the binary's own execute bit for that user.
No code makes the binary executable by others, and the caller side keeps farm binaries at 0700 (`internal/gatecli/pair.go:283`).

### [MEDIUM] Shared cache contents kept from an earlier server stay root-owned
**Location:** internal/farmserve/ramroot.go#ownSharedDirs
**Issue:** `sweep` keeps `prebuilt`, `gocache` and `gomodcache`, and `mountTmpfs` keeps a tmpfs already mounted.
`ownSharedDirs` chowns the three top directories alone, so entries written by an earlier server's root-run commands stay unwritable to the run user.

### [MEDIUM] The mount walk's skip rules and the table's unescape have no test
**Location:** internal/farmserve/namespace_linux.go#readOnlyRemounts
**Issue:** `TestRunnerNamespacesAndMounts` runs the walk over the host's real table only.
These rules can break without any test failing:
- below a mask;
- covered by a later entry;
- already read-only;
- a memory type outside the injected set;
- an injected memory-type path;
- `\040` unescaping.

### [LOW] The fallback retries on any start error and calls it a refused namespace
**Location:** internal/farmserve/runsession.go#startRunner
**Issue:** The retry and its warning follow any error of the nested start, such as a missing binary.

### [LOW] The refuse-then-retry branch has no test
**Location:** internal/farmserve/runsession.go#startRunner
**Issue:** The gatecli rig selects the shared namespace up front, so the refusal path never runs in a test.

### [LOW] Run-user failure misnames its way forward, and the install directory's mode depends on the RAM root
**Location:** internal/farmserve/serve.go#prepareRAMRoot
**Issue:** The warning tells an operator already running as root to start the farm as root.
`prepareInstallDirs` runs only when the mount and the run user both succeed.

### [LOW] The bind remount clears nosymfollow
**Location:** internal/farmserve/namespace_linux.go#remountFlags
**Issue:** `remountFlags` does not keep `nosymfollow`, so a mount that had it loses it.

### [LOW] Orphan reaping has no test
**Location:** internal/farmserve/runner_integration_linux_test.go#TestRunnerMode
**Issue:** A `reapUntil` that waited for the commands pid alone would pass every test.

### [LOW] The read-only root is pinned only indirectly
**Location:** internal/farmserve/namespace_integration_linux_test.go#TestRunnerNamespacesAndMounts
**Issue:** The `disk` row reads the package directory's mount, which may not be `/`.

### [LOW] Root-mode preparation that needs no root has no test
**Location:** internal/farmserve/ramroot.go#own
**Issue:** `runDir.own`'s no-follow walk and the install directory's chmod can run unprivileged, but no test drives them.

### [LOW] Two lymdirs constants claim the farm's Go directory
**Location:** internal/lymdirs/dirs.go:239
**Issue:** `FarmGoDir` is new, `FarmGoDirName` already existed, and their docs describe the same directory.

## Rejected

- The Go directory path `/var/lib/lymfarm-go` against D11's `/var/lib/lym-farm-go`: the install directory already landed as `/var/lib/lymfarm`, the goal point names no path, and the summary states the choice.
- A nil `root` dereference at `connection.go:181`: a grant needs `root.newRun`, so `startRun` never runs with a nil root.
- `LYM_GATE_TEST_PID` checked against `$PPID` in `TestRunnerMode`: it compares two independent readings, not a value computed the way the code computes it.
- The removed `AnEscapedProcessHoldingTheResultPipeDoesNotHoldTheRun` and `ACrashedRunnersStrayProcessIsKilled` rows: the new `AProcessThatLeftTheRunnersGroupEndsWithTheRun` row still covers a stray holding the result pipe. An init cannot `kill -9` itself, so the crash row is replaced, not loosened.
- `checkGone` and the runner-mode sleep check moving from a polled wait to an immediate check: that tightens them.
