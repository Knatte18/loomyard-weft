---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lymfarm/main.go:208
    summary: The new serve flag's name is written twice, as the literal test-toolchains in serveOptions and as the gatecli test constant farmToolchainsFlag, against PATTERN-code-conventions' Named constants rule.
    fix: "Declare one exported constant for the flag in internal/farmwire/pairing.go beside SlotsFlag and SwappedFlag, for example `TestToolchainsFlag = \"-test-toolchains\"`, with a doc comment saying it names a test server's toolchain parent in place of its test root's. In cmd/lymfarm/main.go serveOptions register it as `flags.String(strings.TrimPrefix(farmwire.TestToolchainsFlag, \"-\"), \"\", \"\")`, as SlotsFlag is registered. In internal/gatecli/farmrun_integration_linux_test.go delete the farmToolchainsFlag constant and its comment, and use farmwire.TestToolchainsFlag in startServer there and in the auth test's startServer in internal/gatecli/farm_integration_linux_test.go. Both files already import farmwire. Leave the older -test- literals alone."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/farmrun_integration_linux_test.go#sharedFarmToolchains
    summary: The board entry asks the servers of one test binary to share one toolchain and build store; the diff shares the toolchain parent only, and no added entry narrows the goal, so each own-farm server still pays the cold build the entry names.
    fix: "Leave the code as it is and defer this finding to the run's parent. The change description says a shared build store needs a server mode that mounts no tmpfs, which would run test servers unlike production ones. That design choice is the parent's ruling, not the fixer's. The two choices are: accept the narrowing and file the shared build store as a board note, or build a shared build store as a new task."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/serve_test.go:410
    summary: No test fails if a serving Run stops holding the toolchain parent's live lock shared; the new TestRun row takes that lock itself, so the half of the guarantee that stops a later start from sweeping a live server's unpack is unpinned.
    fix: "In TestRun in internal/farmserve/serve_test.go, extend the subtest that waits on its greeted channel (around line 410), or add one built the same way. Once greeted fires and before cancel, call lock.TryAcquireWriteLock(filepath.Join(dir, lymdirs.FarmToolchainLiveLockName)), with dir being the directory options(dir, ...) puts the toolchain parent in, and assert it reports ok false. After Run returns, assert a second TryAcquireWriteLock reports ok true, and release it. Unverified: that options(dir, ...) sets ToolchainParent under dir; read options in serve_test.go and use the parent it sets. Also unverified: that the assertion fails once the defer in serveHeld is removed. Check that by hand once."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/toolchainstore_test.go:19
    summary: No test fails if storeToolchain stops waiting on the parent's store lock, so two servers that keep one version at once could again replace the copy the other just kept and runs from.
    fix: "Add a row or assertion to TestStoreToolchainKeepsADistributionOnlyWithItsProgram in internal/farmserve/toolchainstore_test.go (package farmserve). The test takes lock.AcquireWriteLock(filepath.Join(<the machine's toolchains>, lymdirs.FarmToolchainStoreLockName)) and starts m.storeToolchain in a goroutine. It polls with a short tick and a deadline until the unpacked distribution's program exists under the staging directory. It asserts the version directory is still absent, releases the lock, waits for storeToolchain's result, and asserts the version is kept. Unverified: the field name that holds the machine's toolchains in that test, and the name of the dist directory under staging (toolchainDistName). Read both in the test and in provision.go."
---

### [BLOCKING] The `-test-toolchains` flag name is declared twice

**Location:** `cmd/lymfarm/main.go:208`, and `internal/gatecli/farmrun_integration_linux_test.go:67`

**Issue:** `serveOptions` registers the literal `"test-toolchains"`, and the gatecli tests declare their own `farmToolchainsFlag = "-test-toolchains"`.
PATTERN-code-conventions' "Named constants" rule says a name that can go stale is one named constant, declared once and referenced everywhere.
`farmwire.SlotsFlag` and `farmwire.SwappedFlag` show where a serve flag that both sides use already lives.
The older `-test-` flags are repeated literals too, but that is older debt, and the rule bars a change from adding another.

### [MEDIUM] The shared build store the board entry asks for is not built

**Location:** `internal/gatecli/farmrun_integration_linux_test.go#sharedFarmToolchains`

**Issue:** The entry's Idea reads "share one toolchain and build store, made once per binary", and its Seen section names "the toolchain send and a cold build" as the cost.
The diff shares only the toolchain parent.
The change description's first design decision keeps the Go build and module caches per server, because they live in each server's tmpfs RAM root.
No `Added after Discussion` entry narrows the goal.
The narrowing may well be sound, but only the parent can accept it.

### [MEDIUM] Nothing pins that a serving `Run` holds the live lock shared

**Location:** `internal/farmserve/serve_test.go:410`

**Issue:** The new row `AStagingDirectoryStaysWhileAnotherLiveServerSharesTheToolchainParent` stands in for the other server by taking the shared lock in the test.
It proves that a start beside a holder leaves staging alone.
It never proves that `serveHeld` takes the lock and keeps it while it serves.
Dropping `defer holdToolchainParent(...)()`, or releasing early, would pass every farmserve test.
The board entry's guarantee would then hold only by timing in the gatecli flows.

### [LOW] Nothing pins that keeps by servers sharing a parent take turns

**Location:** `internal/farmserve/toolchainstore_test.go:19`

**Issue:** The store lock replaces an in-process mutex, so the guarantee now spans processes.
`TestStoreToolchainKeepsADistributionOnlyWithItsProgram` covers only sequential keeps.
The base had the same gap for the mutex, and a break fails runs rather than losing records, so this is LOW.

## Rejected

- code-correctness NIT on `holdToolchainParent` blocking forever when `sole.Release()` fails: in practice `LOCK_UN` never fails on a valid descriptor, and every alternative still leaves that descriptor holding the lock, so no fix makes the start go on.

## Holistic notes

The focus questions were each settled with no defect:
- **Lock window:** the release-then-shared window is safe, since a start unpacks nothing before `holdToolchainParent` returns.
- **Same-process conflicts:** gofrs/flock v0.8.1 opens one descriptor per acquire and closes it on `Release`, so two holders in one process conflict.
- **Store lock:** `storeToolchain` releases the lock on every return, and its staging defer runs on every path.
- **Root-mode start:** `serveHeld` still prepares the parent before the hold.
- **Flag scope:** `-test-toolchains` takes effect only with `-test-root`, as its doc says.
- **Second server:** `refuseASecondFarmAndDrain` is safe on the shared test root.
- **Shared parent cleanup:** `sharedFarmToolchains` lies under the run directory that `tmuxkit.Main` removes.

The change description gives before and after figures from septim for every named test.
It names the host of both runs, and no commit message makes a measurement claim.
Its `two-way` door holds: the diff adds lock files that an older binary ignores, and changes no record format or setting meaning.
