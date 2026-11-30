---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/06-lymfarm-runner-mode.md:25
    summary: "The Constraint that farm worktrees share the farm's build cache is carried by no card: card 6 points HOME at the run's home sibling, which card 7 deletes after every run, so GOCACHE, GOMODCACHE and the go env file resolve per run and every farm run builds and downloads cold"
    fix: "Card 5 creates `plan:internal/lymdirs#FarmGoCacheDirName` and `plan:internal/lymdirs#FarmGoModCacheDirName` (directories in the RAM root), and its `sweep` keeps both beside `FarmPrebuiltDirName`. Card 6's Intent sets `GOCACHE` and `GOMODCACHE` to those directories in every command's env and in the prebuild's env, replacing any value the caller sent, and states that GOENV resolves under the run's home and so holds no setting. Card 6 also gains a row: two runs over trees at different paths reuse the first run's cache entries. The overlay adding both Create glyphs to card 5 passed `lym loom validate-plan --overlay` with no new blocking finding. Whether farm-runner-seccomp-env's D11 environment later moves these directories was not verified, because its decision record is outside this answer key."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/06-lymfarm-runner-mode.md:35
    summary: "Cards 6 and 11 disagree on a farm command's env: card 11 sends the caller's whole env (os.Environ, hub env, run marker), and card 6 both runs commands with env as sent and passes the runner's own env on. One reading drops the run marker, so the process cap never starts. The other keeps the caller's PATH, XDG_RUNTIME_DIR, DBUS address, credentials and its pid as the marker"
    fix: "Card 6 drops 'the runner passes its own environment on' and states that a command's env is the env card 11 sends, with these entries replaced: HOME, TMPDIR, `gateslot.InheritEnv`, the cache entries of F1, PATH set to the runner's own PATH (the same PATH its prebuild finds `go` on), and the `gaterun.EnclosingGateEnv` entry set to the runner's own pid, so the process cap counts this run's processes alone. Card 11 strips `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS` from the sent env, so the 'no systemd scope starter' claim of cards 4 and 6 holds. Its Intent states the bound: the sent env reaches the paired farm only, and D11 narrows it later. Card 6 gains a row: a command's env carries the runner's marker and the process cap trips on the farm when a command spawns past the cap. Whether `proc.RunScopedVia` starts in place with neither variable set was read in its doc comment (`internal/proc/memorycap.go:42-53`) only, not in its Linux body."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/07-farmserve-runs.md:54
    summary: "Card 7's kill path kills only the runner's process group, but `proc.StartTied` starts every command shell in a process group of its own (`internal/proc/tied_linux.go:19`) and Pdeathsig reaches only the shell. A runner killed after outliving timeout plus twice the grace leaves its commands' go test and test binaries running while the run directory is removed and the slots freed (D10, D12)"
    fix: "Card 7's runSession starts the runner with one env entry unique to the run, named by a constant in farmserve, such as the run directory's name. Card 6's runner adds that entry to every command's env. On the kill path card 7 kills the runner's process group and then every process carrying that entry, through `proc.PIDsWithEnv` and `proc.SignalProcess`, before it removes the run directory and releases the slots. Card 7 restates the bound in line 55: a process that clears its environment escapes until farm-runner-namespaces. The kill path's test is F4's."
  - id: F4
    severity: BLOCKING
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/07-farmserve-runs.md:69
    summary: "Card 7's row 'sleep 600 past its timeout plus twice the grace ends with no result' cannot reach the server's outlive-kill: card 6 bounds the attempt at timeout plus grace, and card 4's RunAttempt then returns exit 1 with the timeout flag. So the runner writes a timed-out result first, the row's 'no result' assertion fails, and no test reaches card 7's kill path"
    fix: "Card 7 rewrites the row so the `sleep 600` request returns a result whose timeout flag is set, with the run directory removed afterwards. It adds a row whose `RunnerBinary` is a test shell script that ignores both its closed stdin and SIGTERM and starts a `sleep` in a process group of its own carrying the run's env entry from F3. After timeout plus twice the grace, the row asserts no result, both processes gone, the run directory removed and the slots released. A shell script as runner binary in this tier1 file was not checked against the tier1 rules beyond `PATTERN-test-speed`'s tier table."
  - id: F5
    severity: BLOCKING
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/06-lymfarm-runner-mode.md:37
    summary: "Card 6's runner test starts a built `lymfarm` itself (`lymfarm run`), and card 7's run-session test has the code under test spawn the BuildFarm binary from the test process. `PATTERN-test-isolation` allows a test to start a built lymfarm only through `lymbin.StartFarm`, and no card amends the rule"
    fix: "Card 6 adds `pattern/PATTERN-test-isolation.md` under Edit, rewriting the Testkit bullet at line 196: a test starts a farm server or its start script only through `lymbin.StartFarm`, while a farmserve test may start the runner mode `lymfarm run` from `lymbin.BuildFarm` itself or through the `runSession` under test, and ends it at cleanup. `StartFarm` gives no file descriptor 3, so routing card 6's test through it is no option. The overlay passed `lym loom validate-plan --overlay`. Whether a scan under `cmd/lym` enforces the bullet was not verified."
  - id: F6
    severity: BLOCKING
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/11-gatecli-farm-attempt.md:58
    summary: "The caller-deadline row of card 11's tier0 TestRunFarmAttempt shortens `request.timeoutUnit`, but the deadline is timeout plus twice a grace that is a named constant, so the row waits out twice the production grace. That breaks `PATTERN-test-speed`'s rule that no test waits out a production duration, and the card's 0.3 s estimate"
    fix: "Card 11 adds `internal/gatecli#testRequest` under Edit with a farm-grace field that production fills from the named constant. `farmRunRequest` and `runFarmAttempt` read the grace from it, and the row sets it to a few milliseconds beside the shortened `timeoutUnit`. The overlay passed `lym loom validate-plan --overlay`. `testRequest` is declared in `internal/gatecli/cli.go:159`, in package gatecli."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: internal/gatecli/doc.go
    summary: "Cards 8, 10, 12 and 13 falsify `internal/gatecli/doc.go`, and no card edits it. Card 12 only extends it and card 13 only uses it. Falsified: line 372, one connection per farm; lines 750-758, one report row per slug and gate key; lines 326-329, slots and rerun above the executor seam; lines 346-348 and 385, the status keys"
    fix: "Card 8 adds `internal/gatecli/doc.go` under Edit and rewrites the listen paragraph (one farm at a time, the socket, the drain). Card 10 adds it under Edit and rewrites the Report section (host split, `no_verdict_runs`). Card 12 moves it from Extends to Edit and rewrites the executor passage (the farm attempt takes its own lease, and its local rerun runs outside `retryTier`). Card 13 moves it from Uses to Edit and rewrites the status passages. The overlay with all four passed `lym loom validate-plan --overlay`."
  - id: F8
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/07-farmserve-runs.md:47
    summary: "Card 7 has `dialer.serve` read the held connection through `farmwire.Mux`, whose Serve calls each receiver on its own goroutine (`internal/farmwire/mux.go:32-47`). It never says the tree's data frames are handed off without blocking, so a large upload or slow unpack stalls every other run's lease, start and cancel frames on that connection, which D3's frame cap and buffer exist to prevent"
    fix: "Card 7 states that a run's Mux receiver never blocks. It appends each data frame to the run session's own buffer, from which an unpack goroutine reads. A buffer past `farmwire.RunBufferBytes` ends that run with no verdict, as the listener's relay does on card 8. The scheduler's answers and the queue reports also go out from goroutines other than Serve's. Card 7 gains a `runSession` row: a run whose unpack is held keeps a second run's cancel frame flowing."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/01-farmwire-run-protocol.md:45
    summary: "`TierCommand` (card 1) and `Attempt`'s commands (card 4) carry only line, dir and env, so a tier's `memory_mb` cap (`gaterun.Command.MemoryLimit`, `MemoryMB`, `SessionCapKey`) never reaches the farm. Card 12's bound claims the farm path skips nothing a local attempt runs"
    fix: "Card 1's `TierCommand` gains the tier's memory limit in bytes, its MB and the session cap key's name. Card 4's `Attempt` commands carry them into `gaterun.Command`, and card 11 fills them from `run.tier.MemoryLimit()`, `run.tier.MemoryMB` and the key name `runInvocations` passes. Card 4 states that a scope the farm cannot start under a cap gives `proc.ErrMemoryCap`, which comes back as a refusal and so as no verdict. A `TestFarmRunRequest` row checks that the fields reach the request."
  - id: F10
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/11-gatecli-farm-attempt.md:45
    summary: "Card 11's `farmLease` interface holds only `Run` and `Answer`, but card 12's `runFarm` releases the farm lease before a local rerun and after a verdict, which needs `Release`"
    fix: "Card 11's line 45 makes `farmLease` hold `Run`, `Answer` and `Release` as `gateslot.FarmLease` has them, and card 12's fake leaser implements `Release`."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/12-gatecli-farm-routing.md:72
    summary: "Card 3 says card 12's tier1 parity test pins that the stamp reaches the farm-built prebuilt lym, but neither route there works. `buildvcs.OfFile` passes the zero stamp by card 3's own design. A fixture module's `cmd/lym` cannot import loomyard's `internal/buildvcs`, so its `-X` flags name a variable the binary lacks, and the linker ignores them"
    fix: "Card 12's `TestFarmRunMatchesLocal` reads the farm-built binary's build settings with `debug/buildinfo` and checks that its `-ldflags` setting names `stampedRevision=<the caller's revision>` and `stampedModified=true`. Card 3 gains a tier1 row that builds a main package of this module importing `internal/buildvcs` with `StampFlags` and runs it to print `Running()`. Unverified: that Go records `-ldflags` in a binary's build settings under `-trimpath`."
  - id: F12
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/11-gatecli-farm-attempt.md:36
    summary: "The caller counts timeout plus twice the grace from the start of runFarmAttempt, which takes in the tree send, unpack and git init, while the runner's result comes at runner start plus timeout plus grace. A farm run that timed out with a result is cut to no verdict when setup takes over one grace. Card 4 likewise makes a prebuild ended by the timeout a refusal, so no verdict, where a local run records TimedOut (`internal/gatecli/tierrun.go:589-592`)"
    fix: "Card 11 counts its deadline from the moment `FarmLease.Run` finished sending the tree, and adds a named setup allowance for unpack and `git init`. Card 4's `RunAttempt` returns exit 1 with its timeout flag set, not a refusal, when its context ended the prebuild, as `runInvocations` returns 1 on `ctx.Err()`. Card 4 gains an attempt row: a prebuild cut by a short timeout gives the timeout flag."
  - id: F13
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: internal/gatecli/pair.go#startFarmListener
    summary: "`lym gate farm pair` writes a new port or token and calls `startFarmListener`, which ends a live listener whose address or token differs at once through `runproc.EndRole` (`internal/gatecli/pair.go:342-347`). That cuts its active farm runs with no drain, though D4 drains a listener whose `gate.farm.listen` changes. Card 12 edits the function only to add the start lock"
    fix: "Card 12's Intent on `startFarmListener`: a live listener whose address or token differs is ended at once only when its state records no active farm run. Otherwise pair waits for its drain, bounded by the longest active run's timeout, then starts the new listener, and prints that wait. Card 9's `listenerDrainCause` also drains on a token whose digest differs from the state's `TokenSHA256`, so a token change drains too. That changes card 9's Create signature of `listenerDrainCause`, so the fixer re-runs `lym loom validate-plan --overlay` with that signature."
  - id: F14
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/09-farm-lease-socket.md:49
    summary: "Card 9's drain returns once no granted run is active and cancels only ungranted leases. A lease granted but not yet started is neither, so the drain can exit under it, or wait on it without bound. FarmLease.Run never says what a socket closed before the run start returns"
    fix: "Card 9's drain also releases each granted lease that has sent no run request. Its client then gets the drain as a refusal from `FarmLease.Run`, which returns an error before the run started, so card 12 falls back to a local run. Card 9's `TestSocket` drain row adds a granted lease with no run that gets that error, and line 50's bound names it."
  - id: F15
    severity: MEDIUM
    class: decision
    origin: lens:guard-reach
    location: _lym/plan/06-lymfarm-runner-mode.md:30
    summary: "Card 6 holds a one-slot pool so a nested `lym gate test` inherits a slot as it does locally (D12). On the farm the tree is a bare git init outside any hub, so `resolveHub` reads it as outside every hub (`internal/gatecli/run.go:858`) and a nested call runs unslotted from the worktree's own gate.yaml without ever reading `LYM_GATE_SLOT`"
    fix: "The parent picks one of two. (a) Accept the gap: card 6 keeps the pool, states that a nested call on the farm runs unslotted from the tree's own gate config, which bounds it to the farm run's slot anyway, and drops the 'inherits as it does locally' claim. (b) Build the inheritance: the runner gives a nested call a way to resolve the tree as in a hub, a decision-record change that no card can carry under the current D10."
  - id: F16
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/07-farmserve-runs.md:50
    summary: "Card 7's unpack refuses only an entry whose path leaves tree. A symlink entry followed by an entry written through it, such as `link -> /etc` then `link/x`, passes that check and writes outside the tree, and the production server runs as root (card 5)"
    fix: "Card 7's `runSession.run` also refuses an entry whose parent path holds a symlink an earlier entry of the stream made, or creates each entry relative to an opened tree directory without following links. It states that bound on what an authenticated caller's stream can write. The run-session test gains a row: a symlink to a directory outside tree, then a file under the link, ends with no result and writes nothing outside tree."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: internal/farmserve/dial.go#dialLoop
    summary: "After card 7 the farm server's served connection starts a runner process per run, but the `dialLoop` doc comment (`internal/farmserve/dial.go:33`) and the dial-loop bullet of `pattern/PATTERN-daemon-wakeups.md:126-129` still say it spawns nothing. Card 7 edits that PATTERN file only to add the sampler's bullet"
    fix: "Card 7 adds `internal/farmserve#dialLoop` under Edit. Its Intent rewrites the `dialLoop` comment and the dial-loop bullet of `PATTERN-daemon-wakeups.md`: each run's runner start is driven by a run start frame, and is no timed wake. The overlay passed `lym loom validate-plan --overlay`."
  - id: F18
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/06-lymfarm-runner-mode.md:7
    summary: "Card 6's `runner_integration_test.go` relies on file descriptor 3 through `ExtraFiles`, which os/exec lacks on Windows, and on process groups. Unlike its `_linux` siblings on cards 5 and 7, it carries no `_linux` suffix"
    fix: "Card 6 renames the Create target and its mentions to `internal/farmserve/runner_integration_linux_test.go`. The overlay passed `lym loom validate-plan --overlay`."
  - id: F19
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/12-gatecli-farm-routing.md:69
    summary: "The row of `TestFarmListenerStartsOnceAndDrains` in which a drain from turning `gate.farm.enabled` off refuses a new lease cannot reach the refusal through a gate call, since with the key off `farmRoute` is false and the call never contacts the listener"
    fix: "Card 12's row requests the new lease directly through `gateslot.RequestFarmLease` on the listener socket after the key turns off, and checks the drain refusal there. A gate call in the same state runs locally without contacting the listener."
  - id: F20
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/11-gatecli-farm-attempt.md:43
    summary: "The farm path skips two lines a local attempt prints. `runTierChecked` prints `envOverrideLine` and heads the log with it (`internal/gatecli/tierrun.go:160-175`). `runTierCommands` computes the trimpath note that `report` prints (`internal/gatecli/run.go:797-799`). Card 11's `tierEnd` and `runFarmAttempt` carry neither"
    fix: "Card 11's `runFarmAttempt` prints `envOverrideLine` and heads the log with it as `runTierChecked` does. `tierEnd` carries the trimpath note that `trimpathLine` computes from the tier env, so `finishTierRun` returns it in `tierResult.trimpathNote`. A `TestRunFarmAttempt` row checks both lines."
  - id: F21
    severity: LOW
    class: scope
    origin: handler
    location: _lym/plan/10-gate-records-host.md:28
    summary: "Card 10 changes what `runReport` reads of a farm record but leaves the other record readers unstated. `longWait` and `ranEveryListedTier` (`internal/gatecli/detachfront.go:506-555`) count a no-verdict farm record as a ran tier and mix farm and local wall times in the cap estimate D18 says must not mix"
    fix: "Card 10's Intent states the choice for `longWait`. Either it skips a call holding a no-verdict record and weighs only records of the caller's host through `HostOr`, with a `detachfront_test` row, or it keeps today's reading, bound by the existing rule that a mis-picked cap costs cache only, never a verdict."
---

### [BLOCKING] The farm's shared build cache is not carried

**Location:** `_lym/plan/06-lymfarm-runner-mode.md:25`

**Issue:** The Constraints say every Go gate build on the farm keeps `-trimpath` so that worktrees at different paths share the farm's build cache.
Card 6 sets `HOME` to the run's `home` sibling, and card 7 deletes the run directory after every run.
With no `GOCACHE` or `GOMODCACHE` set, Go resolves both under `$HOME`, so each run gets an empty cache and module cache, which are then deleted.
The go env file under `$HOME/.config` is empty too.
No card names where the caches live, so the farm builds every run cold.
A `GOCACHE` the caller's env happens to carry names a path on the caller's machine.
D10's rationale already counts a cache bound inside the RAM root, so a cache directory there fits the design.

### [BLOCKING] A farm command's environment is contradictory, and the process cap depends on it

**Location:** `_lym/plan/06-lymfarm-runner-mode.md:35`

**Issue:** Card 11 sends the env a local command would get: `exe.env` from `gateEnv(os.Environ(), hubEnv)` plus `runMarkerEntry(os.Getpid())` (`internal/gatecli/run.go:173-181`), the tier env and the test-cache switch.
Card 6 line 31 runs the commands with their env "as sent", while line 35 says the runner "passes its own environment on beside HOME, TMPDIR and the slot".
Under the second reading the `gaterun.EnclosingGateEnv` marker is gone, so `runMarker` returns "" and `RunCommand` never starts the process cap (`internal/gaterun/command.go:108`).
Under the first reading the marker carries the caller's pid, which can collide with another caller's on the farm.
The command also gets the caller's PATH, while the prebuild finds `go` on the runner's PATH.
It gets the caller's `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`, which decide whether `proc.RunScopedVia` tries a user scope, so the "no scope starter" claim fails.
It also gets every credential of the caller's session.

### [BLOCKING] The runner's kill path leaves the commands' process groups alive

**Location:** `_lym/plan/07-farmserve-runs.md:54`

**Issue:** Card 7 ends a cancelled, lost or overdue run by closing the runner's stdin, then waiting up to the grace and killing the runner's process group.
`gaterun.RunCommand` starts each shell through `proc.StartTied`, which sets `Setpgid` (`internal/proc/tied_linux.go:19`).
So go test and the test binaries sit in a process group that is not the runner's, and Pdeathsig reaches the shell alone.
When the runner ends on its own, its context cancel kills those groups.
When the server must kill it, nothing reaches them, and the session still removes the run directory and frees the slots.
The plan's stated bound, "the process group is the bound", names the runner's group, which holds none of the command processes.

### [BLOCKING] Card 7's overdue-runner row asserts the wrong outcome and reaches no kill

**Location:** `_lym/plan/07-farmserve-runs.md:69`

**Issue:** Card 6 runs the attempt under the timeout plus the grace.
Card 4's `RunAttempt` kills the command at that timeout and returns exit 1 with the timeout flag.
So a `sleep 600` request yields a timed-out result before the server's timeout plus twice the grace.
The row expects no result and a killed runner group.
It would fail as written, and the server's kill path keeps no reaching test.

### [BLOCKING] Runner tests start lymfarm outside lymbin.StartFarm

**Location:** `_lym/plan/06-lymfarm-runner-mode.md:37`

**Issue:** `pattern/PATTERN-test-isolation.md:196` says a test starts a farm server process, a built `lymfarm` or its start script, only through `lymbin.StartFarm`.
Card 6's test runs the `BuildFarm` binary as `lymfarm run` directly, with file descriptor 3, which `StartFarm` cannot give.
Card 7's test has `runSession` spawn that binary from the test process.
No card amends the rule.

### [BLOCKING] A tier0 row waits out the production grace

**Location:** `_lym/plan/11-gatecli-farm-attempt.md:58`

**Issue:** The caller's deadline is the timeout plus twice the grace, and card 11 makes the grace one named constant.
The row shortens only `request.timeoutUnit`, so it waits twice the production grace in real time.
`PATTERN-test-speed` bars a test from waiting out a production duration, and the card's 0.3 s estimate cannot hold.

### [MEDIUM] gatecli's package doc is falsified by four cards and edited by none

**Location:** `internal/gatecli/doc.go`

**Issue:** Four passages go stale.
Line 372 says the listener holds one connection per farm.
Lines 750-758 describe one report row per slug and gate key.
Lines 326-329 put the slots and the rerun above the executor seam.
Lines 346-348 and 385 list the status keys.
Cards 8, 10, 12 and 13 change each of these behaviours.
Card 12 holds the file only under Extends, which adds and never rewrites, and card 13 only under Uses.

### [MEDIUM] The farm side may block the held connection on a run's data

**Location:** `_lym/plan/07-farmserve-runs.md:47`

**Issue:** `Mux.Serve` calls each receiver inline on its own goroutine (`internal/farmwire/mux.go:32-47`).
Card 8 specifies a non-blocking receiver for the listener only.
Card 7 says nothing of how the tree's data frames reach the unpack.
If the unpack runs inline, one large upload holds back every lease request, run start and cancel of other runs on that connection until it finishes.
The D3 rationale names exactly that starvation.

### [MEDIUM] The tier memory cap does not travel to the farm

**Location:** `_lym/plan/01-farmwire-run-protocol.md:45`

**Issue:** `runInvocations` passes `MemoryLimit`, `MemoryMB` and `SessionCapKey` to `gaterun.RunCommand` (`internal/gatecli/tierrun.go:639-643`).
`TierCommand` and card 4's `Attempt` commands carry only line, dir and env.
A tier with `memory_mb` therefore runs uncapped on the farm.
Card 12's bound says the farm path skips nothing a local attempt runs.

### [MEDIUM] farmLease has no Release, but card 12 releases it

**Location:** `_lym/plan/11-gatecli-farm-attempt.md:45`

**Issue:** Card 11's interface holds `Run` and `Answer`.
Card 12's `runFarm` releases the farm lease after a verdict and before the local rerun, and its fake leaser is that interface.

### [MEDIUM] The stamp on the farm-built lym cannot be read as card 3 says

**Location:** `_lym/plan/12-gatecli-farm-routing.md:72`

**Issue:** Card 3 has `OfFile` pass the zero stamp, so `buildvcs.OfFile` on the prebuilt binary shows no revision.
The tier1 fixture is a module of its own, and its `cmd/lym` cannot import loomyard's `internal/buildvcs`.
The linker therefore ignores `-X` on a variable the binary lacks.
Card 12's row names no way to read the identity, so the stamp's end-to-end claim on card 3 (line 30) is pinned nowhere.

### [MEDIUM] The caller's deadline counts the tree send, and a cut prebuild becomes no verdict

**Location:** `_lym/plan/11-gatecli-farm-attempt.md:36`

**Issue:** The caller's deadline runs from the attempt's start, which includes sending, unpacking and `git init`.
The runner's own deadline runs from its start.
A large tree can push a genuine timeout past the caller's deadline, which makes it no verdict and costs a second full local run.
Card 4 makes a prebuild the timeout cut a refusal.
Locally the same cut returns exit 1 and records `TimedOut` (`internal/gatecli/tierrun.go:589-592`).

### [MEDIUM] Pair ends a live listener without its drain

**Location:** `internal/gatecli/pair.go#startFarmListener`

**Issue:** D4 drains a listener whose `gate.farm.listen` changes.
Pair writes a new port when the one it reads is held, and its `startFarmListener` ends a live listener on any address or token mismatch (`internal/gatecli/pair.go:342-347`).
Card 12 edits that function only to add the start lock.
So the one verb that changes the address cuts the runs in flight.
Card 9's drain causes leave out a token change.

### [MEDIUM] A lease granted but not yet started escapes the drain's rule

**Location:** `_lym/plan/09-farm-lease-socket.md:49`

**Issue:** Card 9 cancels only leases waiting for their grant, and returns once no granted run is active.
A lease that holds its grant while its client is still listing or sending the tree is neither.
The drain then either exits under it or waits on it with no deadline on the farm.
Line 50's bound counts neither case.

### [MEDIUM] The nested slot inheritance cannot be reached on the farm

**Location:** `_lym/plan/06-lymfarm-runner-mode.md:30`

**Issue:** `runTest` reads `gateslot.InheritEnv` only inside a hub (`internal/gatecli/run.go:158-166`).
`resolveHub` needs the hub's board (`run.go:858`), and the farm's `tree` has none.
A nested call there takes `loadGate`'s outside-hub path and reads the tree's own gate.yaml, never the slot card 6 holds for it.
Card 6's row only prints the variable.
D12 states this inheritance, so the choice is the parent's.

### [MEDIUM] The tar unpack can write through a symlink out of the tree

**Location:** `_lym/plan/07-farmserve-runs.md:50`

**Issue:** The refusal is lexical: an entry whose path leaves `tree`.
A tar stream may carry a symlink entry and then an entry whose path runs through it.
`WriteWorktreeTar` (card 2) writes tracked symlinks as symlinks, so links already travel.
The authenticated caller is the stream's only author, but the production server runs as root, and no card bounds what such a stream can write.

### [LOW] The dial loop's "spawns nothing" text goes stale

**Location:** `internal/farmserve/dial.go#dialLoop`

**Issue:** Card 7 starts runners from the held connection's serve.
The `dialLoop` comment and the dial-loop bullet in `PATTERN-daemon-wakeups.md` still say the loop spawns nothing.
Card 7 adds only a sampler bullet.

### [LOW] The runner test's file name lacks the _linux suffix

**Location:** `_lym/plan/06-lymfarm-runner-mode.md:7`

**Issue:** The test reads file descriptor 3 through `ExtraFiles` and ends process groups, both Linux-only here.
Its siblings on cards 5 and 7 carry `_linux`, and this one does not.

### [LOW] The drain row reaches no refusal through a gate call

**Location:** `_lym/plan/12-gatecli-farm-routing.md:69`

**Issue:** With `gate.farm.enabled` off, `farmRoute` is false and `ensureFarmListener` is skipped, so a gate call never asks the draining listener for a lease.
The row must ask through `gateslot.RequestFarmLease`.

### [LOW] The farm path drops the env-override and trimpath lines

**Location:** `_lym/plan/11-gatecli-farm-attempt.md:43`

**Issue:** A local attempt prints `envOverrideLine` and logs it first (`internal/gatecli/tierrun.go:160-175`), and `report` prints `tierResult.trimpathNote` (`internal/gatecli/run.go:797-799`).
`runFarmAttempt` bypasses `runTierChecked`, and `tierEnd` lists exit, commands, stops, the timeout flag and the timeout only.

### [LOW] longWait reads farm and no-verdict records unchanged

**Location:** `_lym/plan/10-gate-records-host.md:28`

**Issue:** `ranEveryListedTier` treats a no-verdict record that holds the caller's rendered command as a ran tier.
`callSpan` spans the farm attempt and the local rerun, and farm and local calls mix in `longWait`'s median.
Card 10 states nothing for these readers.
The effect is bounded to the cap choice.

Severity notes: the guard-reach lens raised the nested-slot gap (F15) and pair's undrained end (F13) at BLOCKING.
Both are kept at MEDIUM.
A nested call on the farm still runs inside the farm run's own slot, and a run that pair cuts costs one local rerun, never a false red.
