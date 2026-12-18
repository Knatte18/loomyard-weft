---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/10-peer-start-verb.md:754
    summary: "Cards 10 and 12 plan tier0 tests that replace the repository module lymnet/farmserve with seam fakes (ownUserServes reading true, a passing or failing probeOwnUser, counting startPeerService and startOwnUserServer), which PATTERN-test-stand-ins forbids a change to add"
    fix: "In card 10 (newHarness and TestPeerStart) and card 12 (newStartDeps and the new rows of TestStart_StartsTheFarmServerOnlyWhileOwnUserServingIsOn), drop the fakes of farmserve.OwnUserServes, farmserve.ProbeOwnUser, farmserve.StartPeerService and farmserve.StartOwnUserServer. Move the start choice the rows pin (unit active, own-user server outside the unit, probe refused, ErrNoUserBus or no systemd starts directly) into one exported farmserve function that card 8 creates and cards 10 and 12 call, and test its rows in lymnet/farmserve's own tier0 test beside TestUserUnitsReadEveryRecordedState, over farmkit.Systemd and farmserve's own pid file and probe seam, which are that module's own state. Keep in TestPeerStart and TestStart only rows that drive the real farmserve functions: units over farmkit.Systemd, a state directory with no own-user server, the tent and WSL refusals, the recorded mode and port, the exception and the notes. Restate each card's tier0 estimate and the overview's tier0 budget line. Unverified: that the moved rows still fail once the start choice is broken, and that farmserve's probe seam needs no new field beyond the one card 8 creates."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/09-start-engine.md:639
    summary: "No card records the port of an `offer --ssh` destination as Record.SSHPort, yet card 9 makes SetupPort read SSHPort alone and card 11 relies on the --ssh port becoming the recorded one; TestPeerVerbs fails between cards 9 and 10, card 11's other-port refusal stays unguarded before a peer start, and runOffer's port-moved note becomes dead"
    fix: "In card 9's Intent, have storeSetupDestination record SSHPort from the destination's port when the record holds none, beside Record.SSH, and say SetupPort then reads it; this keeps setupNote (internal/peercli/verbs.go:64) and the TestPeerVerbs revoke row (internal/peercli/cli_test.go:199) true until card 10 rewrites them. In card 11's Intent, compare an --ssh port with SSHPort, and drop or rework runOffer's port-moved note (internal/peercli/verbs.go:153-156), whose two SetupPort reads can no longer differ once an offer leaves a recorded SSHPort unchanged. No target changes: card 9 already targets lymnet/peerengine#storeSetupDestination and card 11 already targets internal/peercli#runOffer."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/12-machine-start-units.md:841
    summary: "Card 12's startOwnUserServer starts a loaded own-user unit without card 10's check for a server running outside the unit, and falls through to a direct spawn on any failed State call where card 10 does so only on ErrNoUserBus, against D10's start only through the unit"
    fix: "In card 12's Intent for startOwnUserServer: before a unit start, ask farmserve.OwnUserServes, and when a server runs outside a unit that is not active, report it running with the pid and leave the unit enabled and not started, as card 10 words it; fall through to d.farmServer only on a machine not Booted, a unit not loaded, or a State call returning farmserve.ErrNoUserBus, and fail the outcome with any other State error and its way forward. Add rows for both to the card's test list, held to F1's rule on fakes."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/08-farm-process-units.md:574
    summary: "The peer service unit has Restart=always and no RestartPreventExitStatus, so a unit started while a directly started peer service holds the lock exits RunningExit and systemd restarts it until its start limit fails the unit"
    fix: "In card 8's Intent for PeerServiceUnit, add RestartPreventExitStatus= naming RunningExit beside Restart=always, and the unit file text TestPeerStart asserts. In cards 10 and 12, say that a unit start whose process exits RunningExit leaves the directly started service serving, reported as running outside the unit, and that the unit takes over at the next boot."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/13-hub-drops-windows-script.md:871
    summary: "internal/gateslot/doc.go:153 and internal/lymdirs/doc.go:29 still say pair writes the farm machine's setup script, and card 13 lists neither as an Edit target"
    fix: "In card 13, add `internal/gateslot/doc.go` and `internal/lymdirs/doc.go` under **Edit:**, drop `internal/lymdirs/doc.go` from its **Uses:**, and say in its Intent that both docs say the hub keeps the farm machine record alone and that the packages line names the farm machine's root step. In card 8, drop `internal/lymdirs/doc.go` from **Uses:** (and the then empty **Uses:** heading), since card 13 now targets it. Checked with validate-plan --overlay together with F6: no new blocking finding."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/04-root-step-scripts.md:310
    summary: "pattern/PATTERN-lym-files.md's list of the peers directory's files misses lym-farm-setup.cmd (card 4), peer-service.lock (card 7), peer-service.log and the user unit directory (card 8), and only card 1 edits that background"
    fix: "Add `pattern/PATTERN-lym-files.md` under **Edit:** of card 4 and card 7 and under **Extends:** of card 8, each Intent naming the file it adds to the background's peers-directory list (card 8 also the user unit directory under the config home). Checked with validate-plan --overlay together with F5: no new blocking finding."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/04-root-step-scripts.md:394
    summary: "Cards 4 and 8 name no file for their new tests of different tiers, and card 4 empties setup_integration_test.go without saying whether the file stays, while PATTERN-test-speed holds one tier per test file"
    fix: "In card 4, say that TestThePeerSetupScriptPassesTheShellSyntaxCheck (tier1) takes the place of the deleted test in lymnet/peerengine/setup_integration_test.go and that TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot (tier0) lies in a tier0 file such as peerengine_test.go. In card 8, name a tier0 file for TestUserUnitsReadEveryRecordedState and a file of its own for the tier3 TestContract_TheRealSystemctlAnswersAsRecorded."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/04-root-step-scripts.md:395
    summary: "Card 4 deletes TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts and places each of its checks except the script file's 0600 mode (setup_integration_test.go:396), and setupScriptMode's comment that the script holds the policy and the peers' keys goes stale"
    fix: "In card 4, either add the 0600 mode check to TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot and reword setupScriptMode's comment in lymnet/peerengine/setup.go to the reason the mode still holds, or state that the mode check is dropped because the script carries no secret and reword the comment to match; card 4 already targets renderSetupScript's file through its peerengine edits."
  - id: F9
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/04-root-step-scripts.md:338
    summary: "WriteRootSteps' quiet no-op without Dirs.Lym or a valid port cannot be reached from its one caller, peerengine.Start, which records a checked port and runs with Dirs.Lym set, and would let LackingRootSteps name a script never written"
    fix: "In card 4's Intent for WriteRootSteps, replace the sentence that it writes nothing without Dirs.Lym or a port from 1 to 65535 with a refusal that names the missing field as a wiring fault."
---

### [BLOCKING] Cards 10 and 12 add stand-ins of farmserve

**Location:** `_lym/plan/10-peer-start-verb.md:754`, and card 12's test paragraph at `_lym/plan/12-machine-start-units.md:848`.

**Issue:** `TestPeerStart` gets fakes for every farmserve start function. `newHarness` sets "no running own-user server, a passing probe, and process starters that count their calls", and rows flip `ownUserServes` to true and fail the probe. Card 12's `newStartDeps` adds a counting `peerService` and a failing `probeOwnUser`.

Each of these seams is filled in production by `lymnet/farmserve` (`OwnUserServes`, `ProbeOwnUser`, `StartPeerService`, `StartOwnUserServer`), which is a module of this repository. `pattern/PATTERN-test-stand-ins.md` says "when another module fills the seam in production, the fake simulates that module" and "No change adds a stand-in this rule forbids". Neither fake is a counting wrapper that passes through, since neither reaches the real function.

The PATTERN-fit bullet makes this BLOCKING. The `farmkit.Systemd` stand-in for `systemctl` is allowed, because it replaces an outside program below farmserve, the one module that reaches it.

### [BLOCKING] No card records the `--ssh` port as `SSHPort`

**Location:** `_lym/plan/09-start-engine.md:639`

**Issue:** Card 9 makes `Record.SetupPort` return `SSHPort`, and changes `storeSetupDestination` only to check the port through `sshdest`. That function still writes only `Record.SSH` (`lymnet/peerengine/setup.go:68-79`).

Card 11 says a farm-user machine "takes the `--ssh` destination's port as its recorded one, as `storeSetupDestination` does today". No card's targets do that, and card 11 targets no peerengine symbol.

From card 9 on, three things go wrong:
- `setupNote` (`internal/peercli/verbs.go:64`) always takes its "no SSH destination yet" branch, so the `TestPeerVerbs` revoke row (`internal/peercli/cli_test.go:199`) fails until card 10.
- `runOffer`'s port-moved note (`verbs.go:153-156`) can never fire.
- Before a `lym peer start`, card 11's refusal of an `--ssh` with another port lets the port through, and `Record.SSH` moves off the port sshd holds.

The repo-invariants, guard-reach and handler reviews all found this; it is one finding.

### [MEDIUM] Card 12 starts a unit beside a server running outside it

**Location:** `_lym/plan/12-machine-start-units.md:841`

**Issue:** Card 10 handles an own-user server that runs outside the unit: it leaves the unit enabled and not started (`10-peer-start-verb.md:736`). Card 12 starts any loaded unit once the probe passes. The unit's process then finds the lock held and exits `RunningExit`, which `RestartPreventExitStatus` keeps down. The unit is left failed, and the outcome reads started.

Card 12 also spawns directly on any failed `State` call, where card 10 does so only on `ErrNoUserBus`. D10 says "Once a unit exists, `lym peer start` and `lym machine start` start that process only through it", and that the unit takes over "once that server has ended".

### [MEDIUM] Peer service unit restarts in a loop beside a direct start

**Location:** `_lym/plan/08-farm-process-units.md:574`

**Issue:** The sequence that triggers the loop:
1. Card 10's no-bus fallback or card 12's seam starts the peer service directly.
2. A later `lym peer start` or `lym machine start` starts the unit, which neither card guards against.
3. The unit's process finds `peer-service.lock` held, returns `ErrRunning` and exits `RunningExit` (card 7).
4. `Restart=always` restarts it until systemd's start limit fails the unit.

D10 sets `Restart=always` and does not forbid a `RestartPreventExitStatus=` beside it.

### [LOW] Two docs still say pair writes the setup script

**Location:** `_lym/plan/13-hub-drops-windows-script.md:871`

**Issue:**
- `internal/gateslot/doc.go:153` reads "The farm machine's setup script, which `lym gate farm pair` writes, installs them".
- `internal/lymdirs/doc.go:29` says the farm machines directory holds "each farm machine's setup script and record".

After card 13 neither is true. Card 13 lists `lymdirs/doc.go` only under Uses, and no card lists the gateslot doc. Moving `lymdirs/doc.go` to card 13's Edit list alone trips `uses-later-target` against card 8's Uses entry. The proposed fix drops that Uses entry too, which the overlay check accepts.

### [LOW] The lym-files background misses the new peers-directory files

**Location:** `_lym/plan/04-root-step-scripts.md:310`

**Issue:** `pattern/PATTERN-lym-files.md:133-141` lists what the peers directory holds. Card 1 edits that passage for the setup record directory only. Three cards add files there without listing the background:
- card 4: `lym-farm-setup.cmd`
- card 7: `peer-service.lock`
- card 8: `peer-service.log`, plus the user unit directory

### [LOW] New tests of different tiers name no file

**Location:** `_lym/plan/04-root-step-scripts.md:394`

**Issue:** Card 4 deletes the only test in `setup_integration_test.go`. It adds one tier0 and one tier1 test without saying which file each goes in. Card 8 adds a tier0 test and a tier3 test the same way. `PATTERN-test-speed` holds one tier per test file. Its own test catches a mixed file, so this stays LOW.

### [LOW] Card 4 drops the setup script's mode check

**Location:** `_lym/plan/04-root-step-scripts.md:395`

**Issue:** The deleted test checks `info.Mode().Perm() != 0o600` (`lymnet/peerengine/setup_integration_test.go:396`). Card 4's account of where each check goes ("its key-line and offer-junk checks are `KeyLines`' test, its script checks the tier0 test above and its `sh -n` the new tier1 one") gives this one no place. Meanwhile the card keeps "mode 0600, as today".

`setupScriptMode`'s comment in `setup.go` gives the policy and the peers' keys as the reason for the mode. The new script holds neither.

### [LOW] `WriteRootSteps`' quiet no-op is unreachable

**Location:** `_lym/plan/04-root-step-scripts.md:338`

**Issue:** `peercli`'s production directories always set `Dirs.Lym`. `Start` refuses a port outside 1 to 65535 before it calls `WriteRootSteps`. So the "writes nothing" branch has no production input that reaches it. If wiring ever broke, `LackingRootSteps` would name a `sudo sh <path>` for a script that was never written.

## Rejected

- guard-reach finding 5, the keys mode's "user is not lymfarm" branch is unreachable: card 3 names the input that reaches it (`lym farm keys <other user>`, its test's second row). D8's bound has `lym` decide keys for the farm user's account alone, beside the wrapper's own check, so the branch is the stated third layer and not dead code.
- repo-invariants finding 1 and guard-reach finding 3: kept, merged into F2 as one defect.
- repo-invariants finding 3 at MEDIUM: kept as F7 at LOW, since `PATTERN-test-speed`'s own test refuses a file that mixes tiers.

Focus verdicts that raised no finding:
- **Constraints.** The `gate.farm.slots` move-table entry already stands in the tree (`internal/gateslot/config.go:355-357`, a `CrossMove` with `Drop: true` and a warning), so no card needs to carry it. PATTERN-lym-release has no new channel in this part, because the peer service carries no release here; release carrying is peer-service-pairing's.
- **Scope.** No card adds scope the record does not license.
- **D10 and D11.** Card 4 carries the tailnet-only discovery port, its scoped firewall rule and the ten-minute retry. Card 8 carries `RestartPreventExitStatus`. Card 10 carries enable-without-start beside a running own-user server, the lingering-refused root step, the tent refusal and the strand run. Cards 9 and 10 carry the WSL exception and the later farm-user run.
- **Tiers.** Placing the `lym peer start` and record criteria at tier0 follows PATTERN-test-speed's lowest fitting tier, and the constraint wins over the criteria's tier labels. The tier0 budget sums below 60 s.
- **Glyphs and arrows.**
  - Re-sign arrows stand where a signature changes: `pinHubs`, `lowestFreePort`, `withRevokedPorts`, `renderSetupScript`, `SetupSSHD`, `writeFarmMachineSetup` and `updateFarmMachine`.
  - `Approve` keeps its signature.
  - `KeyLines`, `SyncPolicy` and `HasFarmUser` are Creates.
  - Card 8's Extends only add text.
- **Verify lines.** No Verify line names a raw test command.
