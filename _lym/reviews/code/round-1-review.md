---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/farmserve/serve.go:211
    summary: "The farm server re-execs itself on a swap and on a rollback, but the new image never calls `proc.ReapInheritedChildren` before it starts a child, which PATTERN-child-processes requires of a process that re-execs itself."
    fix: "In `serveHeld` in internal/farmserve/serve.go, when `opts.Swapped` is set and before `opts.Probe` runs (the start probes spawn the runner's probe), call `proc.ReapInheritedChildren()` from internal/proc. Log the pids it returns at Info, and log a returned error at Warn without failing the start. Add `-swapped` start's reap to the `Swapped` field's doc in `Options`. Unverified: no file of internal/farmserve or cmd/lymfarm imports internal/proc today; check that no import guard of the farm packages refuses it, and if one does, make the call from `serve` in cmd/lymfarm/main.go when `opts.Swapped` is set, before `farmserve.Run`."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/provision.go:416
    summary: "A caller whose Provision arrives while a swap holds provisions is refused at once and stays down for the whole connection; when the swap's probe then fails, nothing restarts or closes that connection, so the caller's leases are refused with a way forward that never comes true. The early return also skips the removal of the Go stream's staging directory."
    fix: "Make a provision wait out a swap's hold instead of refusing. In internal/farmserve/provision.go, give `machine` a channel that `holdProvisions` makes and `releaseProvisions` closes, and have `provision` wait, before `enterProvision` counts it, until that channel closes or its ctx ends. On ctx end, return the current restarting refusal and remove `staging` before returning, as the doc above `provision` promises. Change `enterProvision`'s doc to say it waits. Add a tier0 row to the farmserve tests: hold provisions, start a provision, release, and check the provision runs and is met; and a row where ctx ends during the hold and the refusal comes back with the staging directory removed."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/farmserve/update.go:357
    summary: "A server the start script started as `lymfarm.previous` (its installed binary missing or failing its probe) swaps the new binary onto the previous path. The rename of its own binary to the previous path is a no-op. The swapped start then removes `lymfarm.previous`, its own running binary and runner, at its first connection, which leaves the install directory with no server binary."
    fix: "In `swap` in internal/farmserve/update.go, put the new binary at the installed server's path, `filepath.Join(u.opts.InstallDir, <installed name>)`, rather than at `u.opts.RunnerBinary`, and restart as that path. Keep the own binary as the previous one only when `RunnerBinary` is not already the previous path. When it is, leave it in place, so the previous binary is the one already running. The installed name is `selfexec.FarmBinaryName`, which internal/gatecli/pair.go uses for the start script's `server`. Unverified: whether internal/farmserve may import internal/selfexec; if not, add a `FarmServerName` constant to internal/lymdirs and use it in both places. Add a row to `TestUpdate` that installs the built binary as `lymfarm.previous` with no `lymfarm`, starts it, updates it from another build, and checks that `lymfarm` holds the new build and that a run is served after the first connection."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/farmserve/serve.go:228
    summary: "A server start and a joined handoff clear the refused build. D7 says a failed probe keeps the farm down for that caller until the caller's build changes, and no decision licenses the second lifting condition."
    fix: "Remove the `forgetRefusedUpdate` call and its comment at internal/farmserve/serve.go:228-231 and at internal/farmserve/handoff.go:184-185, and delete `forgetRefusedUpdate` from internal/farmserve/update.go. Reword the way forward of the refusals that name a restart, the machine-failure branch in `probe` and the cause in `restorePrevious`. Each should say the farm takes this build again only once the caller's build changes: fix the cause, then deploy a new lym and lymfarm. In internal/farmserve/doc.go, replace the line saying a start or a handed pairing clears the refusal with one saying the refusal lasts until the caller's build changes. Update the matching bullet of the change description's Design decisions."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/update_test.go
    summary: "No test drives the integrity checks of an arriving binary: a chunk out of order, a binary past `maxUpdateBytes`, or a last chunk whose SHA-256 differs from the one asked for. Each must give the update up, remove its file, lift the hold and close the connection."
    fix: "Add a tier0 table test `TestAnUpdateThatArrivesBrokenIsGivenUp` to internal/farmserve/update_test.go. Build an `updater` with a temp `InstallDir`, `Now`, `UpdateEvery`, a `newScheduler`, a `machine`, a cancellable `ctx` cancelled at cleanup, a `restart` that fails the test, and a `goroutines` WaitGroup waited at cleanup. Take the connection from `callerPair` and `connectionOn`, then `begin` an update and feed `receive` one of three bad streams: a chunk at offset 1 first; one chunk whose data does not hash to the requested build, marked last; and a chunk after setting the update's `size` to `maxUpdateBytes`. For each row, check that the `.update-*` file is gone, `sched.report().Hold` is empty, and the caller end reads the connection as closed. Unverified: that the caller end of `callerPair` reports the farm end's close as a receive error."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/update_test.go
    summary: "No test covers a second caller asking for an update while one is pending: it must be refused with the pending build named, and its connection closed once the pending update ends."
    fix: "Add a tier0 test to internal/farmserve/update_test.go. Begin an update for a first connection with the updater setup from F5. Call `begin` for a second connection with another build, and check that it returns a refusal naming the first build's short id. Give the first update up with `giveUp(p, \"\")`, and check that the second connection's caller end reads its connection as closed."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmwire/pairing_test.go:132
    summary: "`SwappedFlag` is declared frozen, since a server of one build passes it to a server of another, but no test pins its value as the frozen start-script constants are pinned."
    fix: "In internal/farmwire/pairing_test.go, beside the `StartScriptContract` subtest, add a subtest `SwappedFlagIsFrozen` that checks `farmwire.SwappedFlag == \"-swapped\"`. Give it a comment saying that a server of one build restarts a server of another with it."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/provision.go:305
    summary: "No test checks that a swap waits for a provision in progress before it puts the binary in place, or what a provision started during the hold does."
    fix: "Add a tier0 test of `machine` in internal/farmserve: enter a provision, call `holdProvisions`, and check that the returned channel is still open. Leave the provision and check that the channel closes. Then pin the during-hold behavior F2 settles, a provision that waits until `releaseProvisions`, in the same test."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/connection.go:180
    summary: "No test checks that a caller refused inside the 10-minute bound has its connection closed when the bound ends, which is how it asks again."
    fix: "Add a tier0 row to internal/farmserve/update_test.go. Write an update record whose `Swapped` is 9 minutes before an injected `Now`, and inject an `After` that returns a channel the test fires. Request an update of another build, fire the channel, and check that the caller end reads the connection as closed."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmlisten/relay_test.go
    summary: "The lease path's new order in `newRelay`, the down cause before the protocol mismatch, has no test, so reversing it again fails nothing."
    fix: "Add a row to the internal/farmlisten relay tests for a held farm of protocol 1 whose `Down` is set. Check that the lease error names the down cause and does not name the protocol mismatch."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/update.go:389
    summary: "Only the exit-5 branch of an update's probe is tested; a probe that prints another handshake version and a probe that exits 4 for a machine fault each have a refusal message of their own, and neither is covered."
    fix: "Add two rows to the update probe coverage, using `scriptRunner` binaries as `TestUpdate/AnUpdateWhoseProbeFails…` does: one that prints `2` and exits 0, and one that exits 4. Check that the farm's down cause names `handshake version` for the first and `start probes fail on this machine` for the second. Alternatively, add a tier1 test that calls `updater.probe` on each script directly."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/update.go:174
    summary: "Several added branches have no test: `begin` refusing while the farm drains, `restorePrevious` with no previous binary, the start's sweep of `.update-*` leftovers, an update request naming no SHA-256, and the listener closing the connection after a failed send."
    fix: "Add one tier0 row per branch to the matching test. In internal/farmserve/update_test.go, check that `begin` on a draining scheduler returns `drainRefusal`, and that `restorePrevious` with no previous file returns an empty binary. Check that a non-hex request leaves the connection's `mismatch` empty. In the serve tests, check that a start removes a `.update-x` file in the install directory. The listener's send failure may stay untested if no seam fails a send. Unverified: whether the gatecli tests cover the `FarmBinary` wiring in internal/gatecli/farm.go."
  - id: F13
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/farmserve/update.go:381
    summary: "The one-update-per-10-minutes bound counts only a successful swap. A probe that fails records no time, so a caller whose successive builds each fail the probe holds every caller's new grants once per build, with no spacing."
    fix: "Choose one. Accept that a failed probe does not count toward the bound, and say so in internal/farmserve/doc.go's Update section. Or count every probed update: in `swap`, record `Swapped` (or a new `Attempted` field read by `updateRefusal`) before the probe runs, and add a `TestUpdateRefusal` row for a build asked for within the bound of a refused one."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1016
    summary: "The overview's farm section describes the start script, the fetch and the handoff, but not that the listener now sends a farm of another build its lymfarm, which the farm probes, swaps in and keeps the previous of."
    fix: "After docs/overview.md:1017, add one sentence. At each connection the listener sends a farm of another build the lymfarm beside lym, and the farm puts it in place once its active runs end and its probe passes, keeping its own binary as the previous one until it has connected again."
---

### [BLOCKING] The re-exec'd server does not reap inherited children

**Location:** internal/farmserve/serve.go:211 (`serveHeld`), with the re-exec in internal/farmserve/restart_linux.go:17

**Issue:** `Run` replaces the process through `syscall.Exec` after a swap, and again when a swapped start puts the previous binary back. PATTERN-child-processes, under "Reap children", says a process that re-execs itself calls `proc.ReapInheritedChildren` before it starts a child. `internal/proc/reap.go:18-23` gives the reason: the new image keeps the old children but loses the goroutines that waited on them. A grep finds no call to it in internal/farmserve or cmd/lymfarm, and the swapped start soon spawns the runner probe, runners and apt-get.

### [MEDIUM] A provision refused during the swap's hold leaves its caller down after a failed probe

**Location:** internal/farmserve/provision.go:416

**Issue:** While `swapHeld` is set, `provision` returns the restarting refusal, and `finishProvision` (connection.go:231-251) makes `c.down` permanent for the connection. If the probe then fails, `await` releases provisions and `giveUp` closes only the `blocked` connections (update.go:300-323). No restart happens, so this caller of the farm's own build has every lease refused until its connection drops for some other reason. The early return also skips `storeGo`, so the staging directory the doc promises to remove stays until the next start. That LOW from the correctness lens is the same defect at the same line, and it is merged here.

### [MEDIUM] A server running as the previous binary deletes itself after a swap

**Location:** internal/farmserve/update.go:357 (`swap`)

**Issue:** The start script runs `$previous` when the installed `lymfarm` is missing or fails its probe (internal/gatecli/pair.go:468-472). `serve` sets `RunnerBinary` to `os.Executable()`, so it names `lymfarm.previous`. `swap` then renames `own` to `previous`, which is the same path and does nothing, puts the new binary at `own` (the previous path), and restarts as it. `updater.connected` (update.go:338-350) removes the previous path at the first connection. That path is the running binary, and the runner every run executes. The install directory is left with no server binary, which the round's focus asks to rule out. The installed path is missing in exactly the case this is reached from, for example after a crash between `swap`'s two renames.

### [MEDIUM] A start or a handed pairing lifts a refusal that D7 keeps until the caller's build changes

**Location:** internal/farmserve/serve.go:228, internal/farmserve/handoff.go:185

**Issue:** D7: "A probe that fails keeps the old binary, and the farm reads as down for that caller with the cause, until the caller's build changes." `forgetRefusedUpdate` also lifts it at every shortcut start and at every joined handoff. The change description lists this as the writer's own design decision. No added entry records it, and no trailer explains it.

### [MEDIUM] The integrity checks of an arriving binary are untested

**Location:** internal/farmserve/update_test.go

**Issue:** `receive` and `add` (update.go:215-265) give an update up on an out-of-order chunk, a binary past `maxUpdateBytes`, or a SHA-256 mismatch. These checks sit at a trust boundary. Every update test sends a whole, matching binary in order.

### [MEDIUM] A second caller's update during a pending one is untested

**Location:** internal/farmserve/update_test.go

**Issue:** `begin`'s pending branch (update.go:187-192) and `giveUp`'s close of the `blocked` connections (update.go:317-319) run in no test. `TestUpdate`'s first hub is of the farm's build, so it never asks for an update while one is pending.

### [MEDIUM] SwappedFlag is frozen but not pinned

**Location:** internal/farmwire/pairing_test.go:132

**Issue:** The constant's doc says it never changes, because one build passes it to another. If its value is renamed, an older server's restart into the new build fails `serveOptions`, which exits 2. The frozen-contract subtest pins `ServeMode`, `ProbeMode` and the exit codes, but not this flag.

### [MEDIUM] The provisions hold is untested

**Location:** internal/farmserve/provision.go:305

**Issue:** `enterProvision`, `leaveProvision`, `holdProvisions` and `releaseProvisions` keep a swap from cutting an install short. No test checks that the hold waits for a provision in progress.

### [LOW] closeAt at the end of the bound is untested

**Location:** internal/farmserve/connection.go:180

**Issue:** A caller refused inside the bound asks again only because its connection is closed at the bound's end. `Now` and `After` are injectable, but no test fires the close.

### [LOW] The lease path's new down-before-protocol order is untested

**Location:** internal/farmlisten/relay_test.go

**Issue:** `TestDownReason` pins the new order in state.go, but the matching change in `newRelay` (relay.go:104-107) has no row.

### [LOW] Two of the probe's refusal branches are untested

**Location:** internal/farmserve/update.go:389

**Issue:** The other-handshake-version refusal and the exit-4 machine refusal of `probe` each carry their own way forward, and neither is covered.

### [LOW] Several smaller added branches are untested

**Location:** internal/farmserve/update.go:174

**Issue:** These branches run in no test: the draining refusal, `restorePrevious` with no previous binary, the leftovers sweep, a non-hex update request and the listener's close after a failed send.

### [LOW] The update bound counts only successful swaps

**Location:** internal/farmserve/update.go:381

**Issue:** `Swapped` is stamped only after a probe passes. Each new build that fails its probe takes the grant hold again at once. D7's bound sentence, "each swap holds every caller's new grants…", may or may not mean to count these attempts, so the choice is left to the author.

### [LOW] The overview does not mention the self-update

**Location:** docs/overview.md:1016

**Issue:** The user-facing farm section was not updated for the new update path. Every package doc the diff touches was.

## Rejected

- Tests lens: "no test covers `forgetRefusedUpdate` clearing a refusal". F4 removes that behavior, so the test would pin code the fix deletes.
- Correctness lens: "the Go staging directory is left after the early return in `provision`". This was merged into F2, since it is the same early return and F2's fix removes it.
