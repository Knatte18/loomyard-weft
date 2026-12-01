---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gatecli/farmattempt.go#farmEnv
    summary: "farmEnv drops every entry equal to one in the session, so from a strand session (which lym gives the hub env module's variables and the build-server switches) those entries never reach the farm, against D11's 'the hub env module's and the tier's entries and the entries lym sets itself, such as ... the build-server-off entry'; in a nested call the tier's own LYM_TEST_TIER and GOMAXPROCS are dropped too, and with a session X=a, hub X=b and tier X=a the farm gets X=b where the local run gets X=a"
    fix: "In internal/gatecli/farmattempt.go, decide what to send by name, not by value. Build the set of names the gate sets for this call: the names of request.hubEnv.Entries(), of proc.BuildServerOffEnv, of renderTierEnv(run.tier), GOFLAGS (the TierEnv rewrite), enclosingGateEnv and gateslot.PrebuiltLymEnv. Pass that set, or run and request, to farmEnv. Send the last entry of each name in that set whatever the session holds, and leave out only the entries whose name is outside the set and that the session holds unchanged. Keep the farmDroppedEnv drop and the path rewrite. Add rows to TestFarmRunRequest. A hub env entry and a build-server entry equal to the session's are still sent. A tier entry equal to the session's, such as LYM_TEST_TIER=0-1, is still sent. The session X=a, hub X=b, tier X=a case sends X=a. Then correct the farmRunRequest doc, the gatecli doc.go paragraph and the change description's caller-env bullet to match."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/runner_integration_linux_test.go#TestRunnerMode
    summary: "The TheFilterAndTheCoreLimitBoundEveryCommand row expects core=0 0 when the test's own hard core limit is 0, which is what the gate shell has, so under the gate it never checks the acceptance criterion 'has RLIMIT_CORE 1, which still reads 1 after a command sets it to 0', and ulimit=0 passes whether or not the filter skips setrlimit"
    fix: "In the TheFilterAndTheCoreLimitBoundEveryCommand row, stop switching the expected core line to '0 0'. Split the row's assertions: the vsock, io_uring_setup, x32 and prlimit64 lines stay asserted in every environment. When syscall.Getrlimit gives a hard limit below 1, the core-limit assertion is skipped with a t.Skip that names the missing prerequisite: a hard core limit of at least 1, as PATTERN-test-speed's skip rule asks. Put the core-limit assertion in a subtest of its own so the skip leaves the rest asserted. Otherwise it asserts 'ulimit=0' and 'core=1 1'. Unverified: that the subtest still fails once the setrlimit skip rule is removed from runFilter, on a host whose hard limit is at least 1."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/testdata/seccompprobe/main.go#main
    summary: "The prlimit64-with-old probe asks to set RLIMIT_CORE to {1,1}; under a hard limit of 0 an unprivileged process gets EPERM for raising its hard limit with no filter at all, so the row passes without the filter's rule, and the change description's claim that this row 'still shows the filter's RLIMIT_CORE rule acting there' is false"
    fix: "In internal/farmserve/testdata/seccompprobe/main.go set the prlimit64-with-old call's new limit to {0,0} (limit := [2]uint64{0, 0}). A lowering is allowed without the filter, so only the filter's rule yields EPERM. Then delete the '_lym/landing/summary.md' sentence that the row shows the rule acting under the gate, or reword it to match the new probe. Unverified: that the row then fails with the prlimit64 rule removed from runFilter."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/runner_integration_linux_test.go#TestRunnerMode
    summary: "No test sends a farm request with Prebuild set, so the prebuild's tier-only spawn line (a D11 clause), Final applied to BuildEnv, and the build's run settings (GOCACHE in the RAM root, GOFLAGS -mod=readonly) are unpinned"
    fix: "Add a row to TestRunnerMode whose request sets Prebuild with a tree holding a cmd/lym package that builds. A minimal main package is enough, and runRequestOf can lay it out under the run's tree. Run it with LYM_LOG_LEVEL=info in the runner's env, as the environment row does. Assert that the runner's log holds a 'spawning go build of lym' line naming the tier and not the tree path or the go binary. Assert that the command sees LYM_PREBUILT_LYM under the RAM root's prebuilt store. Unverified: that runRequestOf's tree builds with the run's GOPROXY file proxy and no network, so the cmd/lym package must import nothing outside the standard library."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/ramroot_integration_linux_test.go#TestServerReusesItsRAMRoot
    summary: "Only the log file's name in the RAM root is asserted; no test shows a server log line or a runner's standard error landing in lymfarm.log, so reverting logger.SetOutput(file) in openLog or the cmd.Stderr = s.launch.log line in runSession.startRunner passes every test"
    fix: "In TestServerReusesItsRAMRoot, or in a runsession integration test that starts a run through a server, read <RAM root>/lymfarm.log after a start. Assert that it holds a line the server logs at Warn or above. The 'farmserve: the RAM root keeps leftovers of an earlier server' warning of the second start is one, or start the server with LYM_LOG_LEVEL=info and assert a connection line. Assert also that the server's captured stderr no longer holds that line. Unverified: which Warn line each start logs; read serve.go and connection.go for one the test can force."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/serve.go#prepareRAMRoot
    summary: "openLog redirects the server's log into the RAM root before ensureRunUser and ownSharedDirs, so when either fails and prepareRAMRoot gives the root up, the 'serving with no RAM root ... way forward' warning and every later line go to a file in an abandoned root instead of the console the operator watches"
    fix: "In internal/farmserve/serve.go prepareRAMRoot, move the root.openLog() call (with its warning) to just before the final 'return root' of each path that keeps the root. That is the NonRoot early return and the last return after ownSharedDirs succeeds. A path that returns nil then never redirects the log."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/farmserve/sandbox_linux.go#runFilter
    summary: "nativeAuditArch and foreignSyscallBit are declared only in sandbox_linux_amd64.go and sandbox_linux_arm64.go, so internal/farmserve, cmd/lymfarm and internal/farmwire's tests no longer compile on any other Linux GOARCH, and no doc names that bound"
    fix: "Add internal/farmserve/sandbox_linux_other.go with the build constraint 'linux && !amd64 && !arm64'. It defines installRunFilter to return an error naming runtime.GOARCH and the way forward (run the farm on amd64 or arm64). Move runFilter and the filterProgram code under a 'linux && (amd64 || arm64)' constraint, or keep them in sandbox_linux.go and declare the two constants as unused zero values in the new file. Name the bound in the farmserve package doc's runner section."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/testdata/seccompprobe/main.go#main
    summary: "No probe row reaches the filter's foreign-architecture refusal (i386 int 0x80 on amd64), its prlimit64 skip (sets RLIMIT_CORE with a null old limit, returns 0) or its prlimit64 read (null new limit, allowed)"
    fix: "Add probe rows. A prlimit64(0, RLIMIT_CORE, &{0,0}, NULL) is expected 'allowed' with the limit read back unchanged afterwards by prlimit64(0, RLIMIT_CORE, NULL, &old), which must itself be 'allowed'. Extend the row's want string with them. For the foreign architecture, unverified: whether a pure-Go probe can issue an int 0x80 call. If it cannot, name the gap in the farmserve doc's runner section instead."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/runner_integration_linux_test.go#TestRunnerMode
    summary: "The rewritten environment row sends no PATH, so the runner's rule that a sent PATH replaces its base PATH (replaceEnv(baseEnv, request.Env)) is unpinned; the old row pinned the opposite rule and was dropped"
    fix: "In TestRunnerMode's environment row, send a PATH entry such as PATH=<dir of the go binary>:/usr/bin:/bin. Running env needs /usr/bin. Assert that the command's PATH equals the sent value exactly."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: cmd/lymfarm/main.go#serveCommand
    summary: "No test reads a started server's core file size, so D11's RLIMIT_CORE of 1 for the server is unpinned"
    fix: "In a test that starts a server through lymbin.StartFarm, such as TestServerReusesItsRAMRoot, read the server's /proc/<pid>/limits 'Max core file size' line. Assert '1 1' when the test's own hard limit is at least 1, and otherwise skip that assertion naming the prerequisite. Unverified: that the test can learn the server's pid; the install directory's pid file (lymdirs.FarmServerPidName) names it."
  - id: F11
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/farmserve/sandbox_linux.go#LimitCoreDumps
    summary: "On EPERM with a hard limit below 1 LimitCoreDumps keeps that limit (0) as soft and hard and reports success; the Goal and D11 ask for RLIMIT_CORE 1 for the server, the runner and its tree and license no 0, and no Pattern-Departure trailer covers it"
    fix: "Drop the EPERM fallback in LimitCoreDumps so it returns the Setrlimit error. Then a non-root runner under a hard limit of 0 ends before any command, as D11's 'a step that fails ends the runner' asks. In runner_integration_linux_test.go, the rows that start a runner under such a limit then skip, naming the missing prerequisite (a hard core limit of at least 1), per F2. Remove the doc.go 'Bound:' sentence. If the fallback is to stay for the non-root test mode, that is a choice for the run's parent instead."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/ramroot.go#openLog
    summary: "openLog's doc, farmserve/doc.go and cmd/lymfarm's doc say no line of the server's log reaches a disk, but logger.SetOutput leaves the logger's durable trace sink untouched, which writes every Info-and-above record to <anchor>/.lym/logs whenever the process's cwd is in a lym worktree, and lines logged before openLog go to the process's stderr"
    fix: "Narrow the three claims to what the code does. The server's and its runners' log lines go to the log in the RAM root once it is open, and to the server's standard error before that. The logger's durable trace sink arms only inside a lym worktree, which a farm server, started from its install directory's script, never runs in. Change openLog's doc in internal/farmserve/ramroot.go, the 'Once its RAM root is mounted' sentence in cmd/lymfarm/main.go and the RAM root paragraph in internal/farmserve/doc.go."
  - id: F13
    severity: LOW
    class: consistency
    origin: handler
    location: PATTERN.md
    summary: "PATTERN-gate-farm is marked (test) over several clauses, but its check TestFarmRunRoute holds only the importers of internal/farmwire and the /run mask. It also admits internal/gatecli, internal/gateslot and internal/testkit/farmkit, which the entry does not name. With no background file, nothing marks the dialling-out, travelling-files, RAM, loopback and vsock clauses as held by review or by another test, as internal/pattern/doc.go asks of a multi-rule entry"
    fix: "Add pattern/PATTERN-gate-farm.md and link it from the entry line with ' — [background](pattern/PATTERN-gate-farm.md)'. The link is stripped from the entry's rule text, so the declared text is unchanged. In it, mark each clause with what holds it. TestFarmRunRoute holds the importers, with its allowed list of packages and why each may import the protocol, and the /run mask. TestRunnerMode (tier1) holds vsock refused, RAM caches and the run's env. Review alone holds dialling out and which caller files travel."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: "The change description says only a hub env or tier env PATH reaches the farm, but envconfig's LoadConfig refuses PATH, so only a tier env PATH can"
    fix: "In _lym/landing/summary.md's 'A sent PATH wins over the base PATH' bullet, replace 'only a hub env or tier env PATH reaches the farm' with 'only a tier env PATH reaches the farm, since the hub env module refuses PATH'."
  - id: F15
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/sandbox_linux.go#LimitCoreDumps
    summary: "The 'if err = unix.Getrlimit(...)' reassignment clears a Setrlimit EPERM when the hard limit is at least 1, so that path would report success with the limit unset; lowering a hard limit never returns EPERM, so the path is not reached today"
    fix: "If F11 keeps the fallback, read the current limit into its own error variable and set err from the fallback Setrlimit only. The original EPERM then stays when the hard limit is at least 1. If F11 drops the fallback, this goes with it."
  - id: F16
    severity: NIT
    class: scope
    origin: lens:code-scope
    location: internal/farmserve/runner.go#runRequest
    summary: "The runner removes XDG_RUNTIME_DIR and DBUS_SESSION_BUS_ADDRESS through FinalEnv.Unset; D11 has the runner set XDG_* itself and asks no removal, and the caller already drops both through farmDroppedEnv"
    fix: "Either drop sessionBusEnv and the Unset from internal/farmserve/runner.go, leaving the caller's farmDroppedEnv drop as the one removal, or keep it and state in the farmserve doc's runner section why the runner also removes them. The change description's 'XDG_RUNTIME_DIR is removed, not redirected' bullet gives the reason."
---

### [BLOCKING] The caller drops gate-set entries the session already holds

**Location:** `internal/gatecli/farmattempt.go#farmEnv`

**Issue:** `farmEnv` leaves out each entry whose whole `NAME=value` string is in `request.sessionEnv`.
The env module's doc says lym exports the module's variables, and the build-server switches, to every process it starts for the hub, strand panes included (`internal/envconfig/doc.go:1-13`).
This session holds `GOFLAGS=-trimpath`, `MSBUILDDISABLENODEREUSE=1` and `DOTNET_CLI_USE_MSBUILD_SERVER=0`.
For the usual caller, then, the hub env entries and build-server entries are equal to the session's and never reach the farm.
D11 names exactly these as sent: "the hub `env` module's and the tier's entries and the entries lym sets itself, such as the test-cache-off `GOFLAGS` and the build-server-off entry".
A nested gate call's session already holds the outer tier's `LYM_TEST_TIER=0-1` and `GOMAXPROCS=4` (the hub's `gate.yaml` tier env).
An inner run of the same tier sends neither, so the farm selects tier0 and runs with no GOMAXPROCS bound, against the Constraint that the tier env applies unchanged.
Equality per entry also ignores which duplicate wins.
With session `X=a`, hub `X=b` and tier `X=a`, the local command sees `X=a` and the farm gets `X=b`.
The `farmRunRequest` doc, `gatecli/doc.go` and the change description all claim the entries are sent.

### [MEDIUM] The core-limit row stops checking the limit under the gate

**Location:** `internal/farmserve/runner_integration_linux_test.go#TestRunnerMode`

**Issue:** The row picks `core=0 0` when its own hard limit is below 1, which the change description says is the gate shell's case.
There the acceptance criterion's "RLIMIT_CORE 1, which still reads 1 after a command sets it to 0" goes unchecked.
`ulimit -c 0` exits 0 whether or not the filter skips `setrlimit`.
The test's name says the core limit bounds every command, and its new limits admit the failure the name rules out.

### [MEDIUM] The prlimit64 probe row passes without the filter under a hard limit of 0

**Location:** `internal/farmserve/testdata/seccompprobe/main.go#main`

**Issue:** The probe sets `{1,1}`.
Raising a hard limit from 0 needs `CAP_SYS_RESOURCE` in the initial user namespace, so the kernel returns EPERM with no filter at all.
So the row cannot tell the filter's rule from the kernel's refusal, and the change description's claim that it shows the rule acting under the gate does not hold.

### [MEDIUM] The prebuild path on the farm is untested

**Location:** `internal/farmserve/runner_integration_linux_test.go#TestRunnerMode`

**Issue:** `Final.Apply` on `BuildEnv`, the build's tier-only spawn line that D11 names, and the build's run settings run only when a request sets `Prebuild`.
No test sends one.

### [MEDIUM] The log's destination is untested

**Location:** `internal/farmserve/ramroot_integration_linux_test.go#TestServerReusesItsRAMRoot`

**Issue:** The test asserts the log file exists.
Neither the redirect of the server's lines nor the runners' standard error going to the file is asserted, so either can be reverted with every test passing.

### [MEDIUM] A failed run-user setup hides its own warning in an abandoned root

**Location:** `internal/farmserve/serve.go#prepareRAMRoot`

**Issue:** `openLog` runs before `ensureRunUser` and `ownSharedDirs`.
When either fails, the function returns nil and the server serves with no root.
Its way-forward warning, and every later line, still go to the log file in that root, not to the console.

### [LOW] The package no longer builds on other Linux architectures

**Location:** `internal/farmserve/sandbox_linux.go#runFilter`

**Issue:** The two architecture constants exist only for amd64 and arm64.
A build for linux/386, arm or riscv64 now fails, and the linux/amd64-only cross-compile guard does not see it.

### [LOW] Filter branches no probe row reaches

**Location:** `internal/farmserve/testdata/seccompprobe/main.go#main`

**Issue:** The foreign-architecture refusal, the prlimit64 skip with a null old limit and the prlimit64 read are each untested.

### [LOW] A sent PATH winning is unpinned

**Location:** `internal/farmserve/runner_integration_linux_test.go#TestRunnerMode`

**Issue:** The change description makes this a design decision, but no row sends a PATH.

### [LOW] The server's core limit is unpinned

**Location:** `cmd/lymfarm/main.go#serveCommand`

**Issue:** `lymfarm serve` calls `LimitCoreDumps` first, and no test reads a started server's limit.

### [LOW] The core-limit fallback keeps 0, which D11 does not license

**Location:** `internal/farmserve/sandbox_linux.go#LimitCoreDumps`

**Issue:** D11 sets `RLIMIT_CORE` to 1, soft and hard, and the fallback reports success at 0.
In production the server runs as root and always reaches 1.
In the non-root mode the fallback is reachable, and it is the reason F2's row cannot check the limit.

### [LOW] The "no log reaches a disk" claim is wider than the logger's contract

**Location:** `internal/farmserve/ramroot.go#openLog`

**Issue:** `SetOutput` moves the stderr half only.
The durable trace sink still writes to `<anchor>/.lym/logs` from inside a lym worktree, and lines logged before `openLog` go to stderr.
In production neither reaches a disk.
The start script runs the server outside any worktree, and its stderr is the shortcut's console window.
The three doc claims are unconditional, though.

### [LOW] PATTERN-gate-farm's clauses are not mapped to what holds them

**Location:** `PATTERN.md`

**Issue:** The `(test)` marker stands for a check that holds only two of the entry's clauses.
Its allowed importer list names three packages the entry does not, and no background file marks the other clauses as review-only.

### [LOW] The change description names a hub env PATH that cannot exist

**Location:** `_lym/landing/summary.md`

**Issue:** The hub env module refuses `PATH`.

### [NIT] A Setrlimit EPERM can be swallowed

**Location:** `internal/farmserve/sandbox_linux.go#LimitCoreDumps`

**Issue:** The `Getrlimit` assignment overwrites `err`, so an EPERM with a hard limit of at least 1 would return nil.
The path is not reached today.

### [NIT] The runner removes the session bus variables unasked

**Location:** `internal/farmserve/runner.go#runRequest`

**Issue:** D11 asks the runner to set `XDG_*`.
The removal duplicates the caller's own drop.

## Rejected

- The prebuild's environment lacks `request.Env` (focus entry 3): not a defect. The local prebuild also passes a nil env, so the build sees neither the tier env nor GOFLAGS there either. `-trimpath` and `-p` come from the build's own flags, and `Final` adds the RAM caches and `-mod=readonly`.
- `FinalEnv.Apply` collapses runs of whitespace inside a quoted GOFLAGS value: a quoted value's tokens are unchanged, so the flags Go parses are unchanged in every case but a value holding two spaces in a row. Not worth a finding.
- The seccomp program itself was checked instruction by instruction against D11 for each refused and skipped case: argument halves, x32, foreign architectures, arm64 and jump resolution. no_new_privs reaching every thread through TSYNC and surviving the uid drop's exec was checked the same way. No defect was found.
- The merge danger call (`two-way`, `farm`): the wire format is unchanged, the farm server updates itself from its caller, and a revert restores the old env handling on both sides. No finding.
