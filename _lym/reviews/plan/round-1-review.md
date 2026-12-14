---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:guard-reach
    location: _lym/plan/06-start-script-keeps-release.md:52
    summary: "Card 6's release branch treats an installed release whose probe prints another handshake version as a failed release. It records the release refused and drops it outside the server's lock, then falls through to fetching the pairing's build. So a hub of another handshake version, a dev hub included, swaps the farm off a healthy release."
    fix: "D4's text (a probe that fails for a cause other than the machine) covers a version mismatch, so the parent chooses. (a) Keep D4's letter, and accept that a start from a hub of another handshake version drops the farm's release and fetches its own build. (b) Split the probe outcome in card 6's startScriptRun branch: a probe that exits 0 but prints another version than `$version` records nothing and runs nothing, and the script stops with the way forward 'a signed deploy whose lym speaks handshake version <n>'; only a non-zero exit other than the machine exit reaches the refuse step. Under either choice, card 6 runs the refuse step through `unlocked`, as it runs the later move. While a server holds the lock, the script records nothing and execs the installed server's serve mode, which hands the pairing to the running server as today. Card 6 also adds a TestStartScript subtest for the chosen version-mismatch outcome, beside AnInstalledServerWhoseProbePrintsAnotherHandshakeVersionIsFetchedAgain (internal/gatecli/pair_integration_linux_test.go:270)."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/04-farm-takes-pushed-release.md:97
    summary: "Card 4 breaks TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts (tier1), which no card lists. The test begins its update through u.begin with no incomingRelease attached. Card 4's receive gives such an update up at its last chunk, and with no release running the new swap never renames its own binary, which is the failure the test drives."
    fix: "Add `internal/farmserve#TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` under card 4's **Edit:** list (validate-plan --overlay admits it). Add a Tests bullet: the test writes a pin and a stored release through releasekit into its install directory, whose LymSHA256 is the updater's BuildID, so releaseStore.running names it. It also attaches to the begun update an incomingRelease whose plugin tar arrived whole and checked. The swap then reaches the failing rename of its absent own binary to lymfarm.previous, and the retry close the test awaits. Unverified: that the store card 3 gives updaterIn reads the BuildID the test sets on u.opts."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/04-farm-takes-pushed-release.md:86
    summary: "updater.swap's new previous rule gets one exit wrong and leaves two unstated. On a farm running no release whose server runs as lymfarm.previous (own == previous), it removes the running server's own binary, which every runner launch uses. A failed copy of the previous-release record, and a failed releaseStore.store after the binary is in place, have no stated outcome."
    fix: "In card 4's updater.swap paragraph, state the order and each exit. (1) While no release runs, remove lymfarm.previous and its record only when own != previous, keeping today's keepsOwn guard (internal/farmserve/update.go:402). (2) Copy the running release's record to the previous-release record before renaming own. On a failed copy, return a retry refusal with nothing renamed, as a failed own rename does today. (3) Store the pending release after the rename into the installed path. On a failed store, rename the installed binary back to the update's path and lymfarm.previous back to own when keepsOwn holds, drop the copied previous-release record, and return a retry refusal. A failed swap then never leaves an installed lym that is not the stored release's under a running server whose RunnerBinary is the installed path."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/04-farm-takes-pushed-release.md:105
    summary: "Under card 4, TestUpdate's subtest ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen times out in checkInstalled. Its first listener's release of own is stored by the migration path. The swap to dirty then keeps lymfarm.previous with its record, while checkInstalled waits for the previous binary's removal."
    fix: "In card 4's TestUpdate bullets, add that ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen gives its two listeners releases of one signer, the dirty release's serial above own's. Replace its checkInstalled(t, installed, dirtyBuild) call (internal/farmserve/update_integration_linux_test.go:335) with a check that the installed server hashes to dirtyBuild and lymfarm.previous hashes to own's release, kept with its previous-release record. checkInstalled stays for the subtests whose farm ran no release."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/02-listener-reports-and-pushes.md:141
    summary: "Card 5's receivers join through joinHub, which card 2 rewrites so every joined listener holds a release signed by its own key. An own-key machine gets DecisionNone and never installs. Card 5 cannot take joinHub onto its Edit list, since card 4 uses it."
    fix: "In card 2's TestUpdate bullet, have joinHub take the joined listener's release machine as an argument; TestUpdate's callers pass a releasekit machine holding a release under its own key. Card 5's steps 2 and 3 then pass pin-only machines built with releasekit.Machine, Pin and RecordPlugin, and card 5 keeps joinHub under Uses. Moving joinHub to card 5's **Edit:** list is refused by uses-later-target, since card 4 uses `internal/farmserve#joinHub`."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/06-start-script-keeps-release.md:73
    summary: "Card 6's failing installed release is a script that runs the built lym for the refuse mode. The mode takes its install directory from os.Executable, as farmServe does, which is the built lym's directory and not the install directory. The record is written elsewhere, and the subtests that rely on it fail."
    fix: "In card 6's TestStartScript paragraph, the rig writes a copy of the built lym into the install directory under a name of its own. The failing installed release is a script that execs that copy for the refuse mode and exits 1 for its probe, so the mode's executable directory is the install directory (cmd/lym/farm.go:355-358)."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/02-listener-reports-and-pushes.md:102
    summary: "Step 6 leaves BuildDown empty when the farm runs a release this machine may install, which report cannot decide: the Hello carries serials only, and the offer arrives later. When the exemption fires, a hub of another build takes farm runs before any install, against D5's rationale. An install that fails on a non-probe error then leaves the hub up."
    fix: "Drop the exemption from card 2's step 6. BuildDown is set whenever the Hello's build id differs from own and nothing was pushed, and its way forward says the farm's offer installs its release here when this machine may take it. A successful install replaces this machine's lym, which drains the listener (listenerDrainCause's replaced case, internal/gatecli/farm.go:525-539), and the next listener's connection reports afresh. Card 5's steps 2 and 3 read the receivers' installed files, not their down reason, so they stand."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/02-listener-reports-and-pushes.md:74
    summary: "Card 2 states no behaviour for an empty FarmBinary or a nil Options.Release. Every farmkit listener in other packages' tests sets neither, and gatecli passes a nil Release with FarmBinary set when farmReleaseMachine fails. heldRelease, Options.Release.Production and Options.Release.Lym would then dereference nil, or report would set BuildDown on every such hub."
    fix: "In card 2's hub.update paragraph, state two rules. An empty FarmBinary returns false before any report, as today (internal/farmlisten/update.go:26-28). A nil Options.Release reads as an unlinked machine holding no release: report sends a ReleaseHeld with no key and serial 0 and pushes nothing, the old-farm path sends nothing, and BuildDown names that this machine holds no verified release (internal/gatecli/farm.go:400-443 passes such a Release)."
  - id: F9
    severity: MEDIUM
    class: decision
    origin: lens:guard-reach
    location: _lym/plan/06-start-script-keeps-release.md:56
    summary: "Card 6's stop when neither binary can run the refuse mode is reached mostly by binaries that cannot execute at all, such as a corrupt installed release with no previous server. Its way forward, to free the install directory of whatever blocks the write, names a block that does not exist, and every later start stops the same way."
    fix: "The parent chooses. (a) Keep D4's stop with a true way forward for this case, such as 'remove the stored release, <install dir>/lym-release, on the farm machine as the farm user, then start the farm again'. Keep the blocked-write wording for a mode that ran and failed its write. (b) With no binary able to run the mode, the script drops the stored release itself by removing `$release_sig`, since a release directory without its signature holds no release (WriteRelease's order). It records nothing and goes on as a farm holding no release, accepting that the failed build is not recorded refused."
  - id: F10
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/03-farm-pin-and-records.md:59
    summary: "The farm's release records have three gaps. take's first-pin write is a check-then-write outside the install lock, so two listeners' first ReleaseHeld frames can both be accepted while only one key ends up pinned. A repin drops the stored release, but not a pending or incoming release signed by the old key, which the swap then stores. The install lock named through lymrelease.Dirs sits inside the release directory that RefuseStoredRelease renames aside."
    fix: "In card 3: (1) take writes the first pin under the install lock, rereading the pin there, and returns the key refusal to a listener whose key lost that race. (2) On a key change, repin gives up the updater's pending update and every incomingRelease whose manifest does not verify against the new pin (updater.giveUp with the repin as cause), and releaseStore.store verifies against the pin it reads under the lock. (3) The install lock is `<install dir>/` joined with lymdirs.ReleaseInstallLockName, beside lymdirs.ReleaseDirName and never inside it, since the promotion renames that directory and lymrelease.Install keeps its own lock inside it (internal/lymrelease/install.go:52); card 1's sentence on the lock follows. In card 4, the plugin spool is removed on every drop and at a connection's end before updater.begin, and the lymtemp unpack directory is removed once its tree hash is checked."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/04-farm-takes-pushed-release.md:10
    summary: "Two doc comments that describe the old update path are on no card. connection.requestLease says a caller of another build is refused at once. startFarmOverSSH says the script installs this hub's build when the installed one is of another build."
    fix: "Add `internal/farmserve#connection.requestLease` under card 4's **Edit:** list; its doc comment says a caller the farm refused runs is refused at once, the refusal coming from an update request, a key mismatch or a refused push. Add `internal/gatecli#startFarmOverSSH` under card 6's **Edit:** list; its doc comment says the script fetches this hub's build only while the farm holds no release. validate-plan --overlay admits both."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/01-release-wire-names.md:19
    summary: "Card 1 lists internal/farmwire/doc.go under Extends, while its Intent rewrites the # Update section, whose line 111 says a caller of another build sends an UpdateRequest."
    fix: "Move `internal/farmwire/doc.go` from card 1's **Extends:** list to its **Edit:** list (validate-plan --overlay admits it)."
  - id: F13
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/06-start-script-keeps-release.md:50
    summary: "A promotion cut short between RefuseStoredRelease's renames is finished only when the start script's installed probe fails. When the installed lym passes, the script runs it and the farm stays with no stored release, running a build its update record already refuses."
    fix: "In card 6's branch, when release_sig is absent and previous_sig exists, run the refuse mode with `$refuse_previous` before any probe, so RefuseStoredRelease finishes the promotion and records nothing, as card 3 defines. Then go on as the branch does."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/04-farm-takes-pushed-release.md:71
    summary: "Card 4's refusal of a push to a farm with no pin names the cause of a failed pin write. Card 3's take returns only a refusal string, and also drops a ReleaseHeld that does not decode, so that cause has no source."
    fix: "In card 3, the connection keeps the error of take's pin write. In card 4, the no-pin refusal names that error, or, when no ReleaseHeld was read, says the caller sent no readable release report before its push, and that its next connection reports again."
  - id: F15
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/06-start-script-keeps-release.md:52
    summary: "Card 6's branch falls back to lymfarm.previous whenever its probe passes, without checking that previous_sig exists. With no previous-release record, the refuse mode drops the stored release, and the script still installs and runs a previous server that is no release, against D4's rule that the fallback brings back only a release."
    fix: "In card 6's branch, probe and fall back to the previous server only when previous_sig exists. Otherwise treat the farm as having no previous server: run the refuse mode without `$refuse_previous`, then go on to today's logic."
  - id: F16
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/02-listener-reports-and-pushes.md:140
    summary: "Two widened tier0 tests state no estimate of the seconds they add: card 2's TestDownReason row and card 3's TestRestorePreviousWithNoPreviousBinaryRestoresNothing row (03-farm-pin-and-records.md:119)."
    fix: "Give card 2's TestDownReason row and card 3's TestRestorePreviousWithNoPreviousBinaryRestoresNothing row an estimate each, such as under 0.1 seconds. Update the Tier0 budget line in 00-overview.md's Shared Decisions to the new sum."
  - id: F17
    severity: LOW
    class: decision
    origin: handler
    location: _lym/plan/05-farm-offers-release.md:88
    summary: "Acceptance criterion 2 puts the start of the farm by a listener without a release in the same broad test. Card 5 moves that case to card 6's TestStartScript subtest, a departure from the answer key the parent has not ruled on."
    fix: "The parent chooses. (a) Accept the split, through an added decision-record entry, since the start script is rendered by unexported gatecli code that no farmserve test reaches. (b) Move the broad test into internal/gatecli, where TestStartScript's rig runs the script, and drive the start there."
---

### [BLOCKING] A handshake-version mismatch drops a healthy release and fetches the hub's build

**Location:** `_lym/plan/06-start-script-keeps-release.md:52`

**Issue:** `probe` in the start script returns 1 when the probe exits 0 but prints another version than the pairing's (`internal/gatecli/pair.go:679-686`).
Card 6 sends every failure other than the machine to the refuse step.
So a start from a hub of another handshake version, a dev hub included, records a working release refused and drops it.
With no previous release, the script then goes on to today's logic and fetches that hub's build: the accidental swap this task closes.
The refuse step also runs outside `unlocked`, so a live server's stored release and update record change under it.
D4's wording covers this case, so the choice goes to the parent.

### [BLOCKING] Card 4 breaks a tier1 update test that no card lists

**Location:** `_lym/plan/04-farm-takes-pushed-release.md:97`

**Issue:** `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` (`internal/farmserve/update_integration_linux_test.go:193-264`) drives `u.begin` and `u.receive` directly.
Under card 4, an update with no checked plugin tar is given up at its last chunk.
A swap with no release running never renames its own binary to `lymfarm.previous`, the rename whose failure the test relies on.
Card 4's batch gate fails on this test.

### [MEDIUM] updater.swap's exits are wrong or unstated

**Location:** `_lym/plan/04-farm-takes-pushed-release.md:86`

**Issue:** The removal branch drops today's `keepsOwn` guard (`update.go:402`), so a server started as `lymfarm.previous` on a farm running no release deletes its own binary, which runners launch from (`connection.go:410`).
The card also gives no outcome for a failed previous-record copy or a failed `releaseStore.store` after the rename into the installed path.

### [MEDIUM] TestUpdate's first subtest waits for a previous binary the new rule keeps

**Location:** `_lym/plan/04-farm-takes-pushed-release.md:105`

**Issue:** `checkInstalled` waits for `lymfarm.previous` to go (`update_integration_linux_test.go:169-177`).
Under cards 2 to 4, the first subtest's farm runs a stored release before the swap, so the old binary is kept with its record.

### [MEDIUM] Card 5's receivers cannot be made through joinHub as card 2 leaves it

**Location:** `_lym/plan/02-listener-reports-and-pushes.md:141`

**Issue:** Card 2 gives every `joinHub` listener an own-key release, and `lymrelease.Decide` returns `DecisionNone` for an own-key machine (`internal/lymrelease/decide.go:55-57`).
`validate-plan --overlay` refuses moving `joinHub` onto card 5's Edit list with uses-later-target, so the fix has to come in card 2.

### [MEDIUM] Card 6's rig runs the refuse mode from outside the install directory

**Location:** `_lym/plan/06-start-script-keeps-release.md:73`

**Issue:** The mode takes its install directory from `os.Executable` (`cmd/lym/farm.go:355-358`).
A script that runs the shared built `lym` points it at the build cache, not the install directory.

### [MEDIUM] Step 6's BuildDown exemption cannot be decided at report time

**Location:** `_lym/plan/02-listener-reports-and-pushes.md:102`

**Issue:** The Hello carries only serials (`internal/farmwire/messages.go:88-93`), and the offer's manifest arrives after the report.
A hub left up by the exemption takes farm runs on another build before any install.
D5's rationale forbids that.

### [MEDIUM] No rule for an empty FarmBinary or a nil Release

**Location:** `_lym/plan/02-listener-reports-and-pushes.md:74`

**Issue:** Today's listener guards both (`update.go:26-28`; `accept.go:199,232`).
Card 2's new uses do not, and farmkit listeners and gatecli's fallback reach both states.

### [MEDIUM] The stop when no binary runs the refuse mode names a false way forward

**Location:** `_lym/plan/06-start-script-keeps-release.md:56`

**Issue:** A corrupt installed release with no previous server reaches this stop on every start.
Freeing the install directory changes nothing.
D4 words the stop only for a record the script cannot write.

### [MEDIUM] The install lock leaves the pin, repin and lock path open

**Location:** `_lym/plan/03-farm-pin-and-records.md:59`

**Issue:** Three gaps, each named in the summary.
`lymrelease.Install` keeps its lock inside the release directory (`internal/lymrelease/install.go:52`).
Card 1 reuses `lymrelease.Dirs` for the farm's lock, so a promotion that renames that directory moves the lock a holder has open.
The card also leaves the plugin spool and the unpack directory unremoved on some paths.

### [LOW] Two stale doc comments on no card

**Location:** `_lym/plan/04-farm-takes-pushed-release.md:10`

**Issue:** `internal/farmserve/connection.go:271-273` and `internal/gatecli/farmssh.go:411-414` describe the update and fetch behaviour cards 4 and 6 end.

### [LOW] Card 1 extends a doc it rewrites

**Location:** `_lym/plan/01-release-wire-names.md:19`

**Issue:** `internal/farmwire/doc.go:111` says a caller of another build sends an `UpdateRequest`, which card 1's Intent replaces.

### [LOW] A cut-short promotion is never finished while the installed lym passes

**Location:** `_lym/plan/06-start-script-keeps-release.md:50`

**Issue:** `restorePrevious` reaches `RefuseStoredRelease` only while `running` names a stored release.
Card 6's script reaches it only after a failed probe.

### [LOW] The no-pin push refusal names a cause nothing keeps

**Location:** `_lym/plan/04-farm-takes-pushed-release.md:71`

**Issue:** Card 3's `take` signature returns only a refusal string.

### [LOW] The fallback runs a previous server that has no release record

**Location:** `_lym/plan/06-start-script-keeps-release.md:52`

**Issue:** With no previous-release record, `RefuseStoredRelease` with promote drops the stored release (card 3).
The script then installs and runs the previous server anyway.

### [LOW] Two widened tier0 tests carry no estimate

**Location:** `_lym/plan/02-listener-reports-and-pushes.md:140`

**Issue:** The rubric's plan tier0 budget asks every created or widened tier0 test to state its seconds.

### [LOW] Acceptance criterion 2's start case moved out of the broad test

**Location:** `_lym/plan/05-farm-offers-release.md:88`

**Issue:** The record asks for one broad test holding that case.
Card 5 gives a reason for the split, but no decision-record entry records it.
