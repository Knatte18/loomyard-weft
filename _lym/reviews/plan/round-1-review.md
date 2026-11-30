---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:repo-invariants
    location: _lym/plan/12-lymfarm-main.md:8
    summary: "Card 12's new kit `internal/testkit/farmkit` starts processes, so its non-test file imports `os/exec` (`Start` returns `*exec.Cmd`), and `lymbin.BuildFarm` widens lymbin to build `./cmd/lymfarm`. PATTERN-test-isolation admits `os/exec` only in lymbin (bounded to `go build` of `./cmd/lym`), tmuxkit and llmkit, and `TestEnforcement_TestkitInvariant` fails on any other kit. No card edits the scan, `internal/testkit/doc.go` or the PATTERN background, and the decision record declares no PATTERN-test-isolation change."
    fix: "Ask the parent to choose one of two options. Option 1: the parent records an `Added after Discussion` entry declaring a PATTERN-test-isolation change. The change admits `internal/testkit/farmkit` to the `os/exec` exemption, bounded to starting a built `lymfarm` or a start script in an unprivileged user and mount namespace and ending it at cleanup. It also widens lymbin's exemption to the `go build` of `./cmd/lymfarm`. Card 12 then adds these targets under **Edit:**: `internal/testkit#TestEnforcement_TestkitInvariant` (admit farmkit beside lymbin, tmuxkit and llmkit), `internal/testkit/doc.go` (the exempt-kit sentence) and `pattern/PATTERN-test-isolation.md` (both bounds, and farmkit beside tmuxkit in the tier0 spawn bar of PATTERN-test-speed's list if the parent wants it scanned). `lym loom validate-plan --overlay` reports no blocking finding with those three lines. Option 2: the parent records instead that this part puts the namespace start into lymbin, the one kit already allowed to spawn the binaries it builds. That still needs the same recorded widening of lymbin's bound, and the same three targets on card 12, with farmkit dropped from the Create list."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: _lym/plan/12-lymfarm-main.md:24
    summary: "On `ErrRunning`, `lymfarm serve` waits for a key whenever `/dev/tty` opens. Neither the gate's tied child nor `farmkit.Start` leaves the controlling terminal: `proc/tied_linux.go` sets only Setpgid, and card 12 states no new session. A gate run from an agent's tmux pane keeps the pane's terminal, so card 13's tier1 row, where a second `lymfarm serve` exits 3, blocks on the read or stops on SIGTTIN and never reaches its exit."
    fix: "In card 12's Intent, state that `farmkit.Start` starts each process in a new session (`SysProcAttr.Setsid`, beside the `CLONE_NEWUSER` and `CLONE_NEWNS` clone flags) with stdin a pipe. The started process then has no controlling terminal, and its `/dev/tty` open fails at once. Say that card 13's exit-3 row and card 16's start-script rows rely on this. Keep the key wait in `cmd/lymfarm` for a start from the shortcut's window."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: _lym/plan/11-farmserve-serve.md:35
    summary: "The dial loop redials at once after a lost connection, and a completed handshake resets the backoff to 1 s, so a connection that ends right after its handshake is redialled with no wait. Two cases cause this: two farms reporting one machine name, which card 13 has replace each other, and a listener that closes after the proofs. The loop then spins faster than once a second, against the Constraints' and PATTERN-daemon-wakeups' one-second floor. No card bounds it."
    fix: "In card 11's Intent, replace the rule at line 35: a redial after a lost connection starts at once only when at least 1 s has passed since the previous dial's start, and otherwise waits out the rest of that second through the injected `After`. A pass that connects to no candidate keeps its 1 s to 30 s backoff, and a handshake resets it to 1 s. Add a `TestRun` row in which the caller end completes the handshake and closes at once, and assert that the injected `After` records a wait before the next dial. The rule keeps card 13's tier1 reconnect, whose connection to listener A lives longer than a second, free of waiting. Apply the same wording to the overview's Shared Decision `a lost connection redials at once` if the fixer may edit it; otherwise card 11's rule governs."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/16-gate-farm-pair.md:55
    summary: "D2 says the pasted command writes the start script, then creates the shortcut and runs its target, `wsl -d Ubuntu -u root -- bash <install directory>/start-<hub>`, once. Card 16 instead has the piped install program run the start script itself, which execs the server in the foreground of the piped `wsl` call, and it fixes no order between that pipe and the shortcut's creation. A command that pipes first never reaches the shortcut step while the farm runs, and the target the shortcut names is never the command that runs."
    fix: "In card 16's Intent, fix the order of `renderPairCommand`. It first pipes the install program into `wsl -d Ubuntu -u root --`, and the install program strips carriage returns, creates the directory and writes `start-<hub>` but does not run it. It then creates the shortcut, and last runs the shortcut's exact target once. Add to `TestRenderPairCommand` an assertion that the shortcut's creation comes after the pipe, and that the command ends with the target's run. In `TestStartScriptInstallsAndStartsTheServer`, run the install program, then run `bash <dir>/start-<hub>` through `farmkit.Start` as the target's run."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/08-farmwire-messages.md:42
    summary: "Card 8 declares only `ProtocolVersion`, which card 16 writes as the pairing's handshake version, and `DecodePairing` refuses unknown versions. D2 has a running server handed a pairing of another handshake version drain, not refuse, and the Takes line keeps the hello's protocol version apart from the frozen handshake. Tying the frozen Pairing and Handoff to the protocol version means the first protocol bump makes every stored pairing and every handoff undecodable."
    fix: "In card 8, add `plan:internal/farmwire#HandshakeVersion` -> `const HandshakeVersion = 1` to **Create:**. State that `Pairing` and `Handoff` carry the handshake version, which the frozen part fixes, and that `Hello` carries `ProtocolVersion`. `DecodePairing` refuses a missing or non-positive version, naming the field, and returns any other version for its caller to act on. Under D2 that caller is the server, which drains on another handshake version in farm-pair-bootstrap. Change `TestDecodePairing`'s version row to match, adding a row whose higher version decodes. In card 16, fill the pairing's version from `farmwire.HandshakeVersion`. Before writing it, run `lym loom validate-plan --overlay` with the added Create line; this round did not overlay that line."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/05-gaterun-guards.md:106
    summary: "TestRunTierProcessCap and TestRunTierMemoryGuard stay in gatecli but build their expected lines and fixtures from symbols card 5 moves unexported into gaterun: `processCapLine`, `memoryGuardLine`, `testRunFlagPrefix`, and the moved test files' `guardTree`, `guardLimit`, `guardFloor`, `guardTestDir`, `guardFilter`, `testBinaryPath` and `testBinaryPID`. The scripted `MemoryGuard` seam takes no writer. Today the production guard prints each kill's line itself (`memoryguard.go:287`) and `runTierCommands` never prints it, so the stderr assertion holds only if the scripted seam prints the line, which the card does not say."
    fix: "In card 5's Tests paragraph, state the following. The scripted `ProcessCap` returns a literal cap line, which the row asserts in causes and stderr. The scripted `MemoryGuard` returns `GuardKill` values whose lines are literals declared in `tierrun_test.go`, and writes each line to the request's stderr, as the production guard writes to `Guards`' stderr. The two rows no longer reference `processCapLine`, `memoryGuardLine`, `testRunFlagPrefix`, `guardTree`, `guardLimit`, `guardFloor`, `guardTestDir`, `guardFilter`, `testBinaryPath` or `testBinaryPID`. Say also that the production guard's own printing stays covered by the moved `TestMemoryGuard`."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/15-gate-farm-listen.md:44
    summary: "`farmCandidates`' production `hostname` fill is left unnamed. The obvious fill, `os.Hostname()` in a gatecli production file, fails `TestSoleSource_NoOtherProductionFileReadsTheHostname` in `internal/machinename/machinename_test.go`, which allows `os.Hostname(` only inside `internal/machinename`."
    fix: "In card 15's Intent, state that `runFarmListen` fills `farmCandidates`' hostname seam with `machinename.Hostname`, the package's exported host-name reader, so no gatecli file calls `os.Hostname`. Add `internal/machinename#Hostname` under **Uses:** only if the fixer's `lym loom validate-plan --overlay` run admits it; this round did not overlay it."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/05-gaterun-guards.md:84
    summary: "Card 5 says only that `GuardKill` is `guardKill` exported, while the type's fields `line` and `slicePressure` are unexported (`memoryguard.go:107-112`). A scripted `MemoryGuard` in gatecli then cannot build a kill with a line or a slice-pressure mark, which TestRunTierMemoryGuard's slice-pressure rows need."
    fix: "In card 5's Intent at line 84, state that `GuardKill` has the exported fields `Line` and `SlicePressure`, as it does for `Stops`' fields."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/11-farmserve-serve.md:27
    summary: "`ErrRunning` is wrapped with the pid the pid file names, but the holder writes that file only after taking the lock. A start in that window, or one that finds the pid file unreadable, meets a held lock with no pid, and no rule or row says what the message names then."
    fix: "In card 11's Intent, state that a held lock with no readable pid file returns `ErrRunning` naming the lock file in place of the pid, with the same way forward. Add that case as a `TestRun` row."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/16-gate-farm-pair.md:77
    summary: "TestFarmPair's row for a `lym` with no `lymfarm` beside it does not set `gate.farm.enabled`, so the earlier enabled-false refusal answers it first. As ordered, `ensureFarmToken` also runs before `keepFarmServer`, so the refused pair leaves a token file behind."
    fix: "In card 16, order `runFarmPair` to check for the `lymfarm` beside `lym` before `ensureFarmToken`. Make the row set `gate.farm.enabled` first and assert that no token file was written."
  - id: F11
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/16-gate-farm-pair.md:47
    summary: "`pickListenAddress` decides `held` by comparing the listener state's address with the written key, but no card fixes the form `farmlisten` records. A recorded form other than the key's, such as the bound socket's own address, sends pair down the bind branch against its own live listener and breaks the row where a second pair keeps the address and pid."
    fix: "In card 13's Intent, state that the state records `Options.Addr` exactly as given. In card 16, state that `held` is that string equal to the written `gate.farm.listen` with a live pid."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/16-gate-farm-pair.md:42
    summary: "`runFarmPair` resolves the hub but states no outcome for a run outside every hub, while card 15 gives `listen` a refusal and a row for that case."
    fix: "In card 16's Intent, add the outside-hub refusal with the way forward card 15 uses for `listen`, and add a `TestFarmPair` row that reaches it from a temp directory outside every hub."
  - id: F13
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/08-farmwire-messages.md:39
    summary: "`UpdateChunk` carries one bounded piece of the binary in a JSON body that is frozen for good, but no card names the bound. A raw chunk near 64 KiB, base64-encoded, passes `MaxFrameBytes`, so the size of a fitting chunk is left to whoever writes the sender."
    fix: "In card 8's Intent, name the largest raw chunk (for example 32 KiB) whose encoded `UpdateChunk` body fits `MaxFrameBytes` with its field names and offset. Add to `TestDecodePairing`'s field-name rows an assertion that a chunk of that size encodes under `MaxFrameBytes`."
  - id: F14
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/13-farmlisten-listener.md:30
    summary: "The Constraints have the server's and the listener's long-lived loops join the declared unbounded-wait list. Cards 9 and 11 add `heartbeat.go` and `dial.go`, but card 13's accept loop, which lives as long as `lym gate farm listen` runs, joins neither `cmd/lym#unboundedWaitFiles` nor `PATTERN-daemon-wakeups.md`."
    fix: "In card 13, add `cmd/lym#unboundedWaitFiles` and `pattern/PATTERN-daemon-wakeups.md` under **Extends:**, and name the file that holds `Run`'s accept loop, stating that it blocks on accept with no timed wake and spawns nothing. Run `lym loom validate-plan --overlay` on the added lines first; this round did not overlay them."
  - id: F15
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/06-gaterun-prebuild-stray.md:42
    summary: "Card 6 folds the tier0 `TestStrayFilesLine` rows into a new tier1, git-spawning `TestStrayLine`. That raises the line-format rows from tier0 to tier1. Its git rows (ignored file, new files sorted and quoted, the ten-name cap with the count, a root git cannot list) also repeat `TestRunTierStrayFiles` in `strayfiles_integration_test.go`, which pins each through `runTier`."
    fix: "In card 6's Tests paragraph, make `TestStrayLine` tier0. Its rows call `strayFilesLine` inside package `gaterun` for one name, a quoted name with a comma or a newline, and twelve names capped at ten with the count. Drop its git rows, and name `TestRunTierStrayFiles` and `TestRunGreenAwareFailsATierThatLeavesAStrayFile` as the tests that keep covering `StrayLine` and the folded check."
---

### [BLOCKING] farmkit and lymbin.BuildFarm break PATTERN-test-isolation's kit spawn bound

**Location:** `_lym/plan/12-lymfarm-main.md:8`

**Issue:** `internal/testkit/enforcement_test.go`'s `kitDeniedImports` holds `os/exec`. The scan lets it through only for `lymbin`, `tmuxkit` and `llmkit`, and `internal/testkit/doc.go:9` says the same. `pattern/PATTERN-test-isolation.md` bounds lymbin's exemption to "`go build` of `./cmd/lym` and running that binary under group kill".

Card 12 plans `farmkit.Start(...) *exec.Cmd`, which starts a server or start script under clone flags, and `lymbin.BuildFarm`, which builds `./cmd/lymfarm`. It edits only lymbin's package comment. The task's declared PATTERN changes name only `PATTERN-cli-cobra`, so the plan cannot widen PATTERN-test-isolation on its own. The parent has to record the change; once it does, the three targets the fix names pass `validate-plan --overlay`.

### [BLOCKING] the /dev/tty key wait hangs card 13's exit-3 row under a pane-run gate

**Location:** `_lym/plan/12-lymfarm-main.md:24`

**Issue:** `proc.StartTied` sets only `Setpgid` (`internal/proc/tied_linux.go:19`), so a `lym gate test` run from an agent's tmux pane passes the pane's controlling terminal down to every test process. Card 12 has `lymfarm` open `/dev/tty` on `ErrRunning` and wait for a key. `farmkit.Start` names no new session.

The second `lymfarm serve` of card 13's tier1 row therefore opens the terminal and reads from a background process group. It stops on SIGTTIN, or waits for a key, and the row never sees exit 3.

### [BLOCKING] the redial after a lost connection has no one-second floor

**Location:** `_lym/plan/11-farmserve-serve.md:35`

**Issue:** Card 11 and the Shared Decision redial at once after a loss, and a handshake resets the backoff. Two cases make the connection end right after its handshake:

- card 13 replaces a farm's connection when another arrives from the same machine name;
- a listener closes after the proofs.

In either case the dial loop redials, re-handshakes and loses again with no wait between rounds. That breaks the Constraints' "wake at most once a second" and PATTERN-daemon-wakeups' one-second floor. Flooring the redial at one second from the previous dial's start keeps the tier1 reconnect free of waiting, since the connection to listener A lives for longer than a second.

### [MEDIUM] the pasted command's order departs from D2

**Location:** `_lym/plan/16-gate-farm-pair.md:55`

**Issue:** D2: "The command then creates a desktop shortcut … whose fixed target is `wsl -d Ubuntu -u root -- bash <install directory>/start-<hub>`, and runs that target once."

Card 16's install program runs the start script itself, and the start script `exec`s the server, so the piped `wsl` call stays in the foreground as long as the farm runs. The card does not order the shortcut's creation against that pipe. With the pipe first, the shortcut is only created once the server ends. And the command that starts the farm is never the shortcut's target.

### [MEDIUM] the frozen handshake version is the protocol version

**Location:** `_lym/plan/08-farmwire-messages.md:42`

**Issue:** Card 8 declares only `ProtocolVersion`. `Pairing` and the frozen `Handoff` carry "the handshake version", which card 16 fills with `farmwire.ProtocolVersion`, and `DecodePairing` "refuses unknown versions".

D2 has a server handed a pairing of another handshake version drain, so that version must decode, not be refused. The Takes line also keeps the hello's protocol version apart from the frozen handshake. As planned, the first bump of the protocol version makes every stored pairing, and every handoff from an older start script, undecodable by a build whose decoder may never change.

### [MEDIUM] card 5's rescripted guard rows lose their helpers and their stderr line

**Location:** `_lym/plan/05-gaterun-guards.md:106`

**Issue:** The test helpers these rows read leave gatecli with the moved test files:

- `tierrun_test.go:374` uses `processCapLine`;
- `:452` uses `memoryGuardLine`;
- `:467-494` uses `testRunFlagPrefix`, `guardTree`, `guardLimit`, `guardFloor`, `guardTestDir`, `guardFilter`, `testBinaryPath` and `testBinaryPID`.

The helpers are declared in `memoryguard_test.go:19-37` and `watchdog_test.go:21-27`, which move to gaterun. `TestRunTierMemoryGuard` asserts the kill line in stderr (`:520`). Only the production guard prints that line (`memoryguard.go:287`), and `runTierCommands` never does (`tierrun.go:188-199`). The planned `MemoryGuard func(ctx, pid) []GuardKill` seam has no writer, and the card does not say who prints the line.

### [MEDIUM] farmCandidates' host name must come from machinename

**Location:** `_lym/plan/15-gate-farm-listen.md:44`

**Issue:** `internal/machinename/machinename_test.go:329-341` fails any production file outside `internal/machinename` that holds `os.Hostname(`. `machinename.Hostname` exists (`internal/machinename/machinename.go:165`). Card 15 leaves the production fill of the hostname seam unnamed.

### [LOW] GuardKill's fields are not stated as exported

**Location:** `_lym/plan/05-gaterun-guards.md:84`

**Issue:** `guardKill`'s fields are unexported (`memoryguard.go:107-112`). Card 5 exports `Stops`' fields by name but gives `GuardKill` no field names, and gatecli's scripted kills need both fields.

### [LOW] ErrRunning has no message for a held lock with no pid file

**Location:** `_lym/plan/11-farmserve-serve.md:27`

**Issue:** The holder writes the pid file after it takes the lock. A start in that window, or one that cannot read the file, has no pid to name, and no rule or row covers that case.

### [LOW] TestFarmPair's missing-lymfarm row meets the earlier refusal, and the refusal leaves a token behind

**Location:** `_lym/plan/16-gate-farm-pair.md:77`

**Issue:** The row's hub keeps the template's `enabled: false`, so the enabled refusal answers first. The token is created before the binary check, so a refused pair has already written it.

### [LOW] held compares an address form no card fixes

**Location:** `_lym/plan/16-gate-farm-pair.md:47`

**Issue:** Card 13 records "its pid and address" without saying which form. Card 16 keeps the written address only when it is "held", which needs the two strings to match.

### [LOW] pair has no outside-hub outcome

**Location:** `_lym/plan/16-gate-farm-pair.md:42`

**Issue:** Card 15 gives `listen` an outside-hub refusal and a row for it. Card 16 gives `pair` neither.

### [LOW] UpdateChunk's size bound is unnamed in a frozen shape

**Location:** `_lym/plan/08-farmwire-messages.md:39`

**Issue:** The JSON body of a chunk is base64. Unless the plan names the raw bound, a sender can build a chunk whose encoded frame passes the 64 KiB cap, and `Receive` then closes the connection.

### [LOW] the listener's accept loop joins no declared wait list

**Location:** `_lym/plan/13-farmlisten-listener.md:30`

**Issue:** The Constraints: "Long-lived loops in the server and listener wake at most once a second … their files join the declared list". Cards 9 and 11 add their files to that list; card 13 adds none.

### [LOW] TestStrayLine raises tier0 rows to tier1 and repeats TestRunTierStrayFiles

**Location:** `_lym/plan/06-gaterun-prebuild-stray.md:42`

**Issue:** `TestStrayFilesLine` is tier0 today (`strayfiles_test.go:24`). `TestRunTierStrayFiles` (tier1, `strayfiles_integration_test.go:49`) already pins, through `runTier`, the ignored file, the sorted quoted names, the ten-name cap with its count, the newline name and the unlistable root. Card 6's tier1 `TestStrayLine` re-pins those through git.

## Rejected

- repo-invariants finding 5 (tier0 and tier1 tests may share a file in cards 6, 13, 15 and 16): no card puts tiers together in one file. Tests are planned as package handles, and the tier lint and `cmd/lym/tierpurity_test.go` refuse a mixed file at the card gate, so nothing reaches the tree.
- repo-invariants finding 6 (farmkit is absent from the tier0 spawn scan): this is part of F1's PATTERN-test-isolation change, and F1's fix carries it.
- repo-invariants finding 3's BLOCKING severity: card 15 never prescribes `os.Hostname`. The defect is the unnamed fill, kept as F7 at MEDIUM.
- guard-reach F4's MEDIUM severity: the same loop breaks the Constraints' one-second floor and PATTERN-daemon-wakeups, so it is kept as F3 at BLOCKING, together with the handler's finding on the dial loop.
- guard-reach F2's MEDIUM severity: kept as F8 at LOW, since the compile error the card's wording leaves points straight at its fix.

## Focus departures

- "Forced edits from the new packages and binary: run the repository's own scans and registries …": the scans were read and reasoned over: the testkit invariant, the hostname sole-source scan, unboundedWaitFiles, nocgo, spawn observability, hermetic env, tier purity and the leaf allowlists. None was run through `lym gate test`, since no card's code exists yet to scan.
- "Cards 12, 13, 15 and 16, the tier1 tests … port reuse after a listener stops": the port reuse when listener B binds the port the test picked for it was judged a race the test owns, and raised no finding.
