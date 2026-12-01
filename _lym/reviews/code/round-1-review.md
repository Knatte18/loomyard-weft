---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/gatecli/pair.go#startScriptRun
    summary: The fetch's temporary file name prefix .fetch- is a repeated literal, in the start script and again in the test glob, against PATTERN-code-conventions' one-named-constant rule.
    fix: "Add `FarmFetchPrefix = \".fetch-\"` to internal/lymdirs/dirs.go beside FarmPreviousServerName, with a doc comment saying it opens the temporary name a start script fetches the farm server to in the install directory. In renderStartScript (internal/gatecli/pair.go) add a value line `\"fetch_template=\" + quote(lymdirs.FarmFetchPrefix+\"XXXXXX\")` and in startScriptRun replace `mktemp \"$dir/.fetch-XXXXXX\"` with `mktemp \"$dir/$fetch_template\"`. In internal/gatecli/pair_integration_linux_test.go requireInstalled, glob `filepath.Join(r.pairing.InstallDir, lymdirs.FarmFetchPrefix+\"*\")`."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/handoff.go:291
    summary: A second start that hands over while the server already drains also blocks in awaitLock; once the drained server exits, one waiter serves and the other stays blocked for the new server's whole life, its pairing never joined.
    fix: "In handOff, replace the Draining branch's `return awaitLock(ctx, lockPath)` with a wait that keeps handing over: print the draining notice once, then loop, waiting from handoffRetry doubling to a named ceiling of 8 seconds while the answer stays Draining, and each pass try lock.TryAcquireWriteLock (return the lock when free) and otherwise sendHandoff again, returning nil, nil on a Joined answer from the server that now runs and an error on a refusal. Drop awaitLock once unused. Declare this wait in cmd/lym/daemonwakeups_test.go and PATTERN-daemon-wakeups.md along with F5."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:384
    summary: The gatecli package doc still says the script hands its arguments after the mode word and that a running farm server keeps its pairing until restarted; the diff makes the script probe and fetch, and a running server join or drain.
    fix: "In internal/gatecli/doc.go replace lines 384-385 with: the script hands the pairing to the server on stdin and its own arguments to the server's probe and serve modes; it runs the installed server, or else the kept previous one, once its probe passes, and otherwise fetches the server from the listener by its SHA-256 and checks it before it runs it; a farm server already running takes a handed pairing beside its others, or drains for a server of another handshake version."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:401
    summary: "\"Bound: every connection must pass that proof before it is told anything\" is false now that a bootstrap request is answered with a kept server binary and no proof."
    fix: "In internal/gatecli/doc.go replace line 401 with a Bound line saying every connection but a bootstrap request must pass that proof before it is told anything, and that a bootstrap request, which carries no token, gets only a kept farm server binary of the digest it names."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: cmd/lym/daemonwakeups_test.go:75
    summary: The record's constraint puts the server's long-lived loops on the declared list, but internal/farmserve/handoff.go, holding serveHandoffs' accept loop and the drain's lock wait, is in neither the guard's list nor PATTERN-daemon-wakeups.md.
    fix: "Add \"internal/farmserve/handoff.go\" to the declared list in cmd/lym/daemonwakeups_test.go after internal/farmlisten/drain.go. In pattern/PATTERN-daemon-wakeups.md add a What-counts bullet after the farm listener entries: the farm server's handoff accept loop in internal/farmserve/handoff.go blocks on accept with no timed wake and spawns nothing, and a handing start's wait for a draining server, as F2 leaves it, with its base and ceiling."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/handoff_integration_linux_test.go#TestHandoff
    summary: The handoff socket's owner-only mode, a D2 security property, is pinned by no test; removing the chmod 0600 in listenHandoff passes every test.
    fix: "In TestHandoff's subtest ASecondStartJoinsItsPairingToTheRunningServerAndExitsLeavingItsLiveRun (package farmserve), os.Stat(handoffSocket(filepath.Dir(binary))) and t.Errorf unless err is nil and info.Mode().Perm() == 0o600."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/pair_integration_linux_test.go#TestStartScript
    summary: The start script's try of the kept previous binary, which D2 asks for, has no test; no test writes lymdirs.FarmPreviousServerName.
    fix: "Add a TestStartScript subtest AnInstalledServerThatFailsItsProbeStartsTheKeptPreviousOne: writeExecutable the cut half of rig.built at rig.installed() and rig.built at filepath.Join(rig.pairing.InstallDir, lymdirs.FarmPreviousServerName), os.Remove(rig.kept) so no fetch can succeed, rig.start(t), farmkit.WaitState for one connected farm, and t.Errorf when stderr names no candidate answered."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/pair_integration_linux_test.go#newStartScriptRig
    summary: That an answer failing a check is deleted and the next candidate is tried is untested; every rig has one candidate, so a loop that stopped after the first failed answer passes.
    fix: "Add a TestStartScript subtest that puts a first candidate ahead of the rig's listener: a second listener from farmkit.StartOnFreePort whose Binaries directory holds other bytes under the pairing's digest. Write the start script for a pairing whose Candidates are that address and then the rig's, through runInstallProgram, start it, wait for the rig's listener to record one farm, and check requireInstalled. newStartScriptRig may take the extra candidates as a parameter; unverified that the rig's script path stays the same, since it is derived from the pairing's hub and install directory."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/handoff_integration_linux_test.go#TestHandoff
    summary: A draining server's refusal of a same-version handoff, at serve.go:256, has no test.
    fix: "In TestHandoff's drain subtest, after the wait for 'speaks another handshake version' and before lease.Release, start a third server with startSecond(t, binary, farmwire.HandshakeVersion) and t.Errorf unless exitCode is 1 and its stderr names 'the farm server is ending'."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/handoff.go:421
    summary: server.drain holds s.mu while sched.drain runs grant, which sends each queued lease refusal synchronously over its connection, so one stalled caller blocks the handoff answer, the server's end path and every later handoff.
    fix: "In server.drain, set s.draining under s.mu, unlock, and only then call s.sched.drain() and start the idle wait goroutine with s.loops.Go; keep the early return for a drain already set."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/pair_integration_linux_test.go#TestStartScript
    summary: An installed server whose probe passes but prints another handshake version is fetched again by the script, and no test covers that branch.
    fix: "Add a TestStartScript subtest that writeExecutable's rig.built at rig.installed() and starts the script with -test-handshake-version set to farmwire.HandshakeVersion+1, which the script also hands to the fetched binary's probe; unverified that the fetched binary's probe then still prints the pairing's version, so if it does not, instead make the installed file a shell script that prints another version and exits 0, then wait for one connected farm and check requireInstalled."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmlisten/run_test.go:179
    summary: A bootstrap request whose digest line ends in no newline gets no test row.
    fix: "Add a row to the bootstrap table in TestRun: {\"ADigestLineWithNoNewlineGetsNoAnswer\", farmwire.BootstrapRequest + kept + \"x\", \"\"}."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/serve_test.go#TestRun
    summary: Nothing pins that Run runs opts.Probe only once it holds the lock, or that a handing start runs no probe.
    fix: "In TestRun's held-lock rows set opts.Probe to a func that records a call and returns nil, and t.Error when it was called."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmlisten/server_linux_test.go#TestServerDialsTheNextCandidateAndFollowsAMovedListener
    summary: dialer.replace is reached only by a handoff of the identical pairing, so a replace that kept the old token or candidates passes every test.
    fix: "Hand the second serve a pairing of the same hub whose Candidates name a second listener that holds the same token, and check that the running server connects to that listener once its first connection is dropped; unverified that the test's existing listener-move steps can be reused for this."
---

The diff builds the D2 points the Goal asks for, and every change traces to a Goal point or is forced by one.
These parts match the record: the bootstrap request's routing and digest check, the start script's probe, fetch and check order, the pairing on stdin, the lock taken before the probes, and the join and drain paths.
The block is F1, a repeated path literal that the constraints make blocking.
The MEDIUM findings are one hang on a double drain, three stale doc and declaration sites, and four behaviours D2 asks for that no test pins.

### [BLOCKING] The fetch temporary name prefix is a repeated literal

**Location:** internal/gatecli/pair.go#startScriptRun
**Issue:** `startScriptRun` creates `"$dir/.fetch-XXXXXX"` and `requireInstalled` globs `".fetch-*"`. The same file-name prefix in the install directory is written twice as a literal. `PATTERN-code-conventions` requires a name or path that can go stale to be one named constant. The sibling `FarmPreviousServerName` already lives in `lymdirs`.

### [MEDIUM] A second start during a drain blocks for the next server's life

**Location:** internal/farmserve/handoff.go:291
**Issue:** `drain` returns early when the server already drains, so a second handoff of another version is also answered `Draining`, and that start also waits in `awaitLock`. The drained server's exit releases the lock to one waiter. The other blocks in `lock.AcquireWriteLock` until that new server ends, never hands its pairing over, and keeps its window open with no notice.

### [MEDIUM] gatecli package doc describes the old start script and running-server behaviour

**Location:** internal/gatecli/doc.go:384
**Issue:** Line 384 says the script hands its own arguments after the server's mode word, and line 385 says a running farm server keeps its pairing until restarted. Both contradict `startScriptRun` and `answerHandoff`.

### [MEDIUM] gatecli doc's listener bound is false with the bootstrap request

**Location:** internal/gatecli/doc.go:401
**Issue:** The doc bounds every connection to pass the proof before it is told anything, but `serveBootstrap` answers a tokenless request with a kept binary.

### [MEDIUM] handoff.go's long-lived waits are not on the declared list

**Location:** cmd/lym/daemonwakeups_test.go:75
**Issue:** The record's constraints say the long-lived loops of the server and the listener join the declared list. `serveHandoffs` blocks on accept for the server's life, and the drain wait is unbounded. Neither the guard list nor `PATTERN-daemon-wakeups.md` names `internal/farmserve/handoff.go`.

### [MEDIUM] The handoff socket's root-only mode has no test

**Location:** internal/farmserve/handoff_integration_linux_test.go#TestHandoff
**Issue:** No test reads the socket's mode, so removing `os.Chmod(path, 0o600)` at handoff.go:360 passes the suite.

### [MEDIUM] Trying the kept previous binary has no test

**Location:** internal/gatecli/pair_integration_linux_test.go#TestStartScript
**Issue:** The `$previous` leg of the start script's first loop is never reached by a test.

### [MEDIUM] Trying the next candidate after a failed answer has no test

**Location:** internal/gatecli/pair_integration_linux_test.go#newStartScriptRig
**Issue:** The rig's pairing has one candidate, so the candidate loop's advance past a failed answer is unexercised.

### [MEDIUM] A draining server's refusal of a same-version handoff has no test

**Location:** internal/farmserve/handoff_integration_linux_test.go#TestHandoff
**Issue:** The `s.closed || s.draining` refusal in `join` is reached by no test.

### [LOW] The drain sends lease refusals while holding the server mutex

**Location:** internal/farmserve/handoff.go:421
**Issue:** `scheduler.grant` runs its answer callbacks after its own unlock, but still on the goroutine of `server.drain`, which holds `s.mu`. Those callbacks send over each caller's connection.

### [LOW] A probe that prints another handshake version has no test

**Location:** internal/gatecli/pair_integration_linux_test.go#TestStartScript
**Issue:** The `[ "$printed" = "$version" ]` check that sends a passing but mismatched server to a fetch is uncovered.

### [LOW] A bootstrap line with no newline has no test row

**Location:** internal/farmlisten/run_test.go:179
**Issue:** The `line[len(line)-1] != '\n'` refusal in `serveBootstrap` is reached by no row.

### [LOW] The probe-after-lock order has no test

**Location:** internal/farmserve/serve_test.go#TestRun
**Issue:** Moving `opts.Probe` ahead of the lock, or running it on a handing start, passes every test.

### [LOW] dialer.replace is tested only with an identical pairing

**Location:** internal/farmlisten/server_linux_test.go#TestServerDialsTheNextCandidateAndFollowsAMovedListener
**Issue:** The only same-hub handoff carries the pairing the server already holds, so the swap of token and candidates is unobserved.

## Rejected

- The code-scope lens raised no finding; it found that the kept previous binary is tried but never written, which the Goal assigns to D7 and the change description discloses.
- The start script test's use of the cut ELF for "fails --probe on the binary" exercises the script's non-machine failure branch, which is the behaviour D2 names; no finding.
- The `two-way` merge-danger call holds: the stored pairing format is unchanged, the listener still completes a real farm's handshake, which sends its challenge without waiting, and nothing is pushed outward.
