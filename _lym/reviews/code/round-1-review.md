---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: pattern/PATTERN-sole-parsers.md:5
    summary: "The new on-disk format, the farm's stored pairing, is not on PATTERN-sole-parsers' list, though the entry says a format another task adds joins the list with its sole parser"
    fix: "In `pattern/PATTERN-sole-parsers.md`, under `## Formats and their sole parsers`, add the bullet `The farm server's stored pairing: internal/farmwire, through DecodePairing.` with the path and name in backticks, matching the list's other items. No rule line in `PATTERN.md` changes."
    origin: lens:code-affected-set
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/farmserve/serve.go:129
    summary: "The `wsl -d Ubuntu -u root --` command line is a literal in farmserve's refusal and a second declaration in gatecli's `wslAsRoot`, against PATTERN-code-conventions' named-constant rule"
    fix: "Declare the line once as an exported constant in `internal/farmwire` (for example `WSLAsRoot = \"wsl -d Ubuntu -u root --\"`), which both `farmserve` and `gatecli` already import. Use it in `runningError` (`internal/farmserve/serve.go`) and in place of the literal behind `wslAsRoot` in `internal/gatecli/pair.go`. Keep `wslProgram` for the `.exe` lookup and the argument offset in `renderPairCommand`. Test expectations may stay literal."
    origin: lens:code-affected-set
  - id: F3
    severity: BLOCKING
    class: consistency
    location: internal/gatecli/pair_integration_linux_test.go:104
    summary: "The pair test spells `start-hub`, `lymfarm.pid` and `lymfarm-bin` although lymdirs names those paths; if the pid file is renamed, the no-server-started check passes without checking anything"
    fix: "In `internal/gatecli/pair_integration_linux_test.go` build the three paths from `lymdirs.FarmStartScriptPrefix+pairing.Hub` (line 98), `lymdirs.FarmServerPidName` (line 104) and `lymdirs.FarmServerBinDirName` (line 206)."
    origin: lens:code-affected-set
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/gatecli/pair.go:304
    summary: "pair keeps a live listener on the written address even when the token has changed, so after the token file is removed (the way forward two refusals give) it answers ok with a command the old listener rejects forever, and the old token stays accepted"
    fix: "Add a `TokenSHA256` field (`json:\"token_sha256\"`) to `farmlisten.State` (`internal/farmlisten/state.go`) and set it in `Run` (`run.go`) from the SHA-256 of `opts.Token`. In `startFarmListener` (`internal/gatecli/pair.go`) read the token at `farmTokenPath(location)`, and keep a live listener only when both the address and that digest match; otherwise end it with `runproc.EndRole` before starting the new one. Add a `TestFarmPair` step that removes the token file, pairs again and sees a new listener pid."
    origin: lens:code-correctness
  - id: F5
    severity: MEDIUM
    class: design
    location: internal/gatecli/pair.go:334
    summary: "pair answers ok and prints the command as soon as the listener process starts, so a failed bind, a refusal or ErrRunning from another listener goes unreported"
    fix: "In `startFarmListener` replace `proc.Reap(cmd)` with a goroutine that calls `cmd.Wait` and signals a channel. Then poll `farmlisten.ReadState` with a bounded wait (well under a minute, injectable) until the record's PID is `cmd.Process.Pid`. Return nil when that record has no `BindCause`; return an error holding the `BindCause` when it has one; return an error naming `paths.Log` when the process exits or the bound passes first. Unverified: how long a detached listener takes to write its state on a loaded machine."
    origin: lens:code-correctness
  - id: F6
    severity: MEDIUM
    class: design
    location: internal/gatecli/farm.go:224
    summary: "Listener liveness is only that the recorded pid runs and the record is never cleared, so a pid reused after a crash or reboot shows a live listener with stale farms and makes pair start none while answering ok"
    fix: "Add a probe in `internal/farmlisten`, for example `Held(paths) (bool, error)`: false when `paths.Lock` does not exist, otherwise try `lock.TryAcquireReadLock(paths.Lock)`, release it if taken, and report held when it was not taken (`Run` already waits `lock.ProbeGrace` for such a probe). Make `liveListener` require that the lock is held besides its two present conditions, and pass it the paths at its callers in `farm.go` and `pair.go`. Add a row where a record names a running pid with no listener holding the lock and `lym gate status` reads `live: false` with no farms; no test covers an exited listener without a bind cause today. Unverified: the shared-lock probe on Windows."
    origin: lens:code-correctness
  - id: F7
    severity: MEDIUM
    class: design
    location: internal/gatecli/farm.go:109
    summary: "listen accepts any non-empty hex as the farm token, so a truncated file serves the wildcard listener under a token as short as one byte, while pair refuses anything but 32 bytes"
    fix: "In `runFarmListen` replace `len(token) == 0` with `len(token) != farmTokenBytes` (declared in `pair.go`, same package), keeping the refusal and its way forward, and add a short-token refusal row to `TestFarmListenAuthenticatesTheFarm`."
    origin: lens:code-correctness
  - id: F8
    severity: MEDIUM
    class: design
    location: internal/gatecli/farm_test.go#TestRenderPairCommand
    summary: "No test checks what the desktop shortcut is given (TargetPath and Arguments with its Substring offset), so a wrong offset or a dropped line passes D2's shortcut-target criterion"
    fix: "In `TestRenderPairCommand` assert the lines `$shortcut.TargetPath = (Get-Command wsl.exe).Source` and `$shortcut.Arguments = $target.Substring(4)`, written as literals."
    origin: lens:code-tests
  - id: F9
    severity: MEDIUM
    class: design
    location: internal/gatecli/pair_integration_linux_test.go#TestFarmPair
    summary: "Nothing asserts that lym gate farm pair prints the command, or that the printed command carries this hub's token, digest, port, short name and install directory"
    fix: "In `TestFarmPair`'s `pair` closure return the verb's output too, and assert after the first pair that it holds the token file's content, the kept binary's digest, the written port in a candidate, and `bash /var/lib/lymfarm/start-<short name>`, with the short name read through `fabricengine.ReadShortname`."
    origin: lens:code-tests
  - id: F10
    severity: MEDIUM
    class: design
    location: internal/farmwire/messages.go:19
    summary: "The frozen wire values of the frame types are unpinned except RunData, so renumbering Hello, Candidates, Heartbeat, UpdateRequest, UpdateChunk or RunEnd passes every test"
    fix: "Add a tier0 table in `internal/farmwire/pairing_test.go`, beside the field-name rows, asserting each `FrameType` constant equals its literal number 1 to 7."
    origin: lens:code-tests
  - id: F11
    severity: MEDIUM
    class: design
    location: internal/farmserve/dial.go:131
    summary: "No test shows that a received candidate list is stored, or that an empty or malformed list is ignored, so dropping the store leaves a restarted server dialling stale addresses with every test green"
    fix: "Add `TestRun` rows in `internal/farmserve/serve_test.go` whose caller end reads the Hello, sends a `FrameCandidates` frame and closes: one asserts the stored `hub.json` holds the new addresses, one sends an empty list and asserts the stored addresses are unchanged."
    origin: lens:code-tests
  - id: F12
    severity: LOW
    class: design
    location: internal/gatecli/pair.go:201
    summary: "The token file is created in place and then written, so an interrupted write leaves a partial file that refuses every later pair, and a concurrent pair can read it empty and tell the operator to remove it"
    fix: "In `ensureFarmToken` create the directory, take `lock.AcquireWriteLock(path + \".lock\")` (the path is under the hub's `.lym`), and under it read the file or, when absent, write the new token with `fsx.AtomicWriteBytes`, which writes a 0600 temp file and renames it."
    origin: lens:code-correctness
  - id: F13
    severity: LOW
    class: design
    location: internal/gatecli/pair.go:233
    summary: "keepFarmServer hashes one read of lymfarm and copies a second, so a deploy in between stores another binary under the digest, and the exists check never repairs it"
    fix: "Copy `farmBinary` into the temp file in `binDir` first, compute `gaterun.FileSHA256(partial.Name())`, and rename the temp file to that digest; return that digest."
    origin: lens:code-correctness
  - id: F14
    severity: LOW
    class: design
    location: internal/farmserve/pairings.go:52
    summary: "One unreadable or undecodable stored pairing fails the whole server for every hub, the one just paired included, with no way forward in the error"
    fix: "In `loadPairings` log a warning through `internal/logger` naming the file, and that pasting a new `lym gate farm pair` command replaces it, then skip it and go on. Add a `TestRun` row with one corrupt stored file beside a good pairing."
    origin: lens:code-correctness
  - id: F15
    severity: LOW
    class: design
    location: internal/gatecli/pair.go#renderInstallProgram
    summary: "When the piped install program fails, PowerShell still runs the target, which silently starts an earlier pairing's start script with its old token and candidates"
    fix: "In `renderInstallProgram` remove the old start script before writing (`rm -f`), write to a `.new` sibling and `mv` it into place after `chmod`, keeping every line ending in ` #`. A failed install then leaves no script for the target to run."
    origin: lens:code-correctness
  - id: F16
    severity: LOW
    class: consistency
    location: internal/gatecli/farm.go:98
    summary: "The two farm.enabled refusals send the caller to lym config gate without roleClause, which closes every such gate refusal so a non-prime session reports instead of taking the step"
    fix: "Append `roleClause` (declared in `tiers.go`) to the `gate.farm.enabled` is false refusals at `internal/gatecli/farm.go:98` and `internal/gatecli/pair.go:133`."
    origin: handler
  - id: F17
    severity: LOW
    class: consistency
    location: docs/overview.md:313
    summary: "The overview's gaterun line names only the tied child and low-priority commands, and the tree gains no line for farmwire, farmserve, farmlisten or cmd/lymfarm"
    fix: "Rewrite the `internal/gaterun/` line to name the tied child, CPU watchdog, memory guard, process cap, memory cap lines, prebuilt `lym` and stray-file check, and add one line each for `internal/farmwire/`, `internal/farmserve/`, `internal/farmlisten/` and `cmd/lymfarm/`."
    origin: lens:code-affected-set
  - id: F18
    severity: LOW
    class: scope
    location: docs/overview.md:1008
    summary: "The gate section names lym gate farm listen but never lym gate farm pair, though the plan has the section name the farm verbs"
    fix: "Add a sentence before the `listen` one: `lym gate farm pair` creates the hub's farm token, writes `gate.farm.listen`, starts the listener and prints the one command to paste on the farm machine."
    origin: lens:code-affected-set
  - id: F19
    severity: LOW
    class: consistency
    location: pattern/PATTERN-test-isolation.md:192
    summary: "The new background sentence that a test starts a farm server only through lymbin.StartFarm is false as landed, since farmserve's tests run farmserve.Run in process"
    fix: "In the background sentence say a test starts a farm server process, a built `lymfarm` or its start script, only through `lymbin.StartFarm`. Leave the `PATTERN.md` line, whose exact text the plan fixes."
    origin: lens:code-affected-set
  - id: F20
    severity: LOW
    class: design
    location: cmd/lymfarm/main.go:49
    summary: "No test covers lymfarm's exit 1 on another failure or its clean end on SIGINT or SIGTERM"
    fix: "In `internal/farmlisten/server_linux_test.go` start `lymfarm serve` with a malformed pairing and expect exit 1, and send a running server SIGTERM and expect exit 0."
    origin: lens:code-tests
  - id: F21
    severity: LOW
    class: design
    location: internal/farmserve/dial.go:56
    summary: "No row covers redialling at once when a second or more has passed since the previous dial, since the injected clock never advances"
    fix: "Add a `TestRun` row in `internal/farmserve/serve_test.go` whose `Now` advances two seconds per call, where a lost connection records no floor wait."
    origin: lens:code-tests
  - id: F22
    severity: LOW
    class: design
    location: internal/farmwire/conn_test.go#TestConn
    summary: "No test shows that a period with a sent frame emits no heartbeat, pins the 5 s and 15 s of DefaultTiming, or covers Handshake returning the context's error on cancel"
    fix: "In `internal/farmwire/conn_test.go` add a row that sends a frame, ticks one heartbeat period and sees no heartbeat written before it; assert `DefaultTiming()`'s `Heartbeat` and `Silence` against literal 5 s and 15 s; add a `TestHandshake` row cancelling the context against a silent peer and expecting `context.Canceled`."
    origin: lens:code-tests
  - id: F23
    severity: LOW
    class: design
    location: internal/farmlisten/run_test.go#TestRun
    summary: "No row shows that an authenticated peer whose first frame is not Hello is closed and not recorded, or that the state record is readable by its owner alone"
    fix: "Add a `TestRun` row that handshakes, sends a non-Hello frame, reads end of stream and finds no farm in the state, and assert mode 0600 on `paths.State` off Windows."
    origin: lens:code-tests
  - id: F24
    severity: LOW
    class: design
    location: internal/gatecli/farm_test.go#TestEnsureFarmToken
    summary: "The refusals for a corrupt token file, in both verbs, and for a corrupt stored pairing have no test"
    fix: "Add a corrupt-file row to `TestEnsureFarmToken` expecting the remove-that-file way forward, and a non-hex token row to `TestFarmListenAuthenticatesTheFarm`. The stored-pairing case is the row F14 adds."
    origin: lens:code-tests
  - id: F25
    severity: LOW
    class: design
    location: internal/gaterun/stops.go:64
    summary: "Callers now pass the session cap key into the carried-cap line and no test asserts the line names it, so an unset field passes"
    fix: "In the carried-cap assertions of `internal/gatecli/tierrun_memorycap_linux_test.go` also require the full name of the session memory key, rendered with `configengine.KeyName` from `reedengine`'s constants. Unverified: that every path to the line, the build's included, has such a row."
    origin: lens:code-tests
  - id: F26
    severity: NIT
    class: design
    location: internal/farmserve/serve.go:100
    summary: "The pid file outlives its server, so a second start in the moment before a new holder writes it names the previous, possibly reused, pid in the kill step"
    fix: "After the successful write add `defer os.Remove(pidPath)`, so it runs before the lock is released. A killed server still leaves its file."
    origin: lens:code-correctness
  - id: F27
    severity: NIT
    class: design
    location: cmd/lymfarm/main.go:67
    summary: "SIGINT and SIGTERM are caught before the pairing is read from stdin, and that read ignores the context, so a hand-run serve with no input cannot be interrupted"
    fix: "Give `farmserve.Run` a context-aware read of the pairing: decode it in a goroutine and return when the context ends first."
    origin: lens:code-correctness
  - id: F28
    severity: NIT
    class: consistency
    location: docs/sandbox-howto.md:66
    summary: "The how-to says the dev deploy rebuilds and installs lym, but it now builds lymfarm first as well"
    fix: "Say the dev deploy rebuilds `lymfarm` and `lym` and installs both into `.dev-bin`."
    origin: lens:code-affected-set
---

The move into `internal/gaterun` keeps behaviour, both declared PATTERN changes landed, the merge resolution keeps both sides, and the board note `septim-farm-trial` lists every item D21 names.
The frozen handshake, proof and frame layouts match D5 and cards 8 and 9.
`lym gate test` passed at tier0 on `farmwire`, `farmserve`, `farmlisten`, `gaterun`, `gatecli` and `tools/deploy`, and at tier1 on `farmlisten`, `gatecli` and `tools/deploy`.
The pasted PowerShell command was read, not run.

The open defects are three rule violations, four caller-side faults around the listener and its token, and missing test rows.

### [BLOCKING] Stored pairing is missing from the sole-parser list

**Location:** `pattern/PATTERN-sole-parsers.md:5`
**Issue:** The diff adds the stored `pairings/<hub>.json` format with `DecodePairing` as its one parser, and the entry's background requires such a format to join the list.

### [BLOCKING] The `wsl` command line is spelled twice

**Location:** `internal/farmserve/serve.go:129`
**Issue:** `runningError` writes the literal that `internal/gatecli/pair.go` declares as `wslAsRoot`, so a distro change would leave the `kill` step stale.

### [BLOCKING] Farm path names repeated in a test

**Location:** `internal/gatecli/pair_integration_linux_test.go:104`
**Issue:** Three names `internal/lymdirs` declares are spelled as literals, and the negative pid-file check would pass vacuously after a rename.

### [MEDIUM] A changed token leaves the old listener serving

**Location:** `internal/gatecli/pair.go:304`
**Issue:** The listener reads the token once at start, and `startFarmListener` compares only the address.

### [MEDIUM] pair succeeds while the listener fails

**Location:** `internal/gatecli/pair.go:334`
**Issue:** The listener's exit is discarded and its state is never read after the start.
Two close `pair` runs can also write a new port while the surviving listener serves the old one.

### [MEDIUM] A reused pid reads as a live listener

**Location:** `internal/gatecli/farm.go:224`
**Issue:** The record outlives the listener, and liveness ignores the listener lock.

### [MEDIUM] listen accepts a truncated token

**Location:** `internal/gatecli/farm.go:109`
**Issue:** The two readers of the token file apply different rules, and the lenient one guards a wildcard address.

### [MEDIUM] Shortcut target and arguments untested

**Location:** `internal/gatecli/farm_test.go`
**Issue:** The test checks the `$target` variable and `Save`, never what the shortcut is assigned.

### [MEDIUM] The printed command is untested

**Location:** `internal/gatecli/pair_integration_linux_test.go`
**Issue:** `TestFarmPair` reads only the envelope's `listen`, and no test sets the `pairSeams` fields.

### [MEDIUM] Frozen frame type numbers unpinned

**Location:** `internal/farmwire/messages.go:19`
**Issue:** Both ends share the constants, so a renumbering breaks only against another build.

### [MEDIUM] Candidate persistence untested

**Location:** `internal/farmserve/dial.go:131`
**Issue:** The tier1 move test observes the in-memory update alone.

### [LOW] Token creation is not atomic

**Location:** `internal/gatecli/pair.go:201`
**Issue:** An exclusive create followed by a write exposes an empty or partial file.

### [LOW] Kept server can mismatch its digest

**Location:** `internal/gatecli/pair.go:233`
**Issue:** The digest and the copied bytes come from two reads of a file a deploy renames over.

### [LOW] One bad pairing stops every hub

**Location:** `internal/farmserve/pairings.go:52`
**Issue:** `loadPairings` returns on the first bad file, and the exit 1 does not hold the shortcut's window.

### [LOW] A failed install runs the stale script

**Location:** `internal/gatecli/pair.go`, `renderInstallProgram`
**Issue:** Nothing between the pipe and the final run of the target stops on a failed install.

### [LOW] Gate-config refusals lack the role clause

**Location:** `internal/gatecli/farm.go:98`
**Issue:** The other gate refusals that name `lym config gate` end with it, and these two do not.

### [LOW] Overview tree is stale

**Location:** `docs/overview.md:313`
**Issue:** The line was written at the first move card and not updated by the later ones.

### [LOW] Overview omits `lym gate farm pair`

**Location:** `docs/overview.md:1008`
**Issue:** Only the internal `listen` verb is described, not the operator-facing one.

### [LOW] Test-isolation sentence contradicts the tests

**Location:** `pattern/PATTERN-test-isolation.md:192`
**Issue:** In-process server runs in `internal/farmserve/serve_test.go` start a server outside `StartFarm`.

### [LOW] lymfarm exit paths untested

**Location:** `cmd/lymfarm/main.go:49`
**Issue:** The tests end servers with SIGKILL and cover exits 2 and 3 only.

### [LOW] Immediate redial untested

**Location:** `internal/farmserve/dial.go:56`
**Issue:** Always waiting the full floor would pass.

### [LOW] Heartbeat and cancel behaviour untested

**Location:** `internal/farmwire/conn_test.go`
**Issue:** The documented cancel path has its own drain loop, which listener and server shutdown depend on.

### [LOW] Listener greeting and state mode untested

**Location:** `internal/farmlisten/run_test.go`
**Issue:** Card 13's owner-only record and the refusal of a wrong first frame have no row.

### [LOW] Corrupt-file refusals untested

**Location:** `internal/gatecli/farm_test.go`
**Issue:** Each refusal carries a way forward no test reaches.

### [LOW] Session cap key unasserted

**Location:** `internal/gaterun/stops.go:64`
**Issue:** The move turned a name the function rendered itself into a caller-supplied value with no check.

### [NIT] Stale pid file

**Location:** `internal/farmserve/serve.go:100`
**Issue:** The file is never removed.

### [NIT] serve cannot be interrupted while reading stdin

**Location:** `cmd/lymfarm/main.go:67`
**Issue:** The signal context is installed before a read that ignores it.

### [NIT] Sandbox how-to names only lym

**Location:** `docs/sandbox-howto.md:66`
**Issue:** The dev deploy now builds two binaries.

## Rejected

- Scope lens: the Landlock probe's move to `lymtemp` (`51ef125dc`) is unrequested scope. It is forced: the merged parent's file breaks the temp-root rule, whose scan covers every Go file, and reverting it restores the violation.
- Correctness lens list: a non-cancel accept error such as EMFILE ends the listener. The plan pins an accept loop with no timed wake, and the error is returned, not swallowed.
- Tests lens aside: the `pairSeams` fields are set by no test. The plan card asks for the struct; the missing output assertion is F9.
