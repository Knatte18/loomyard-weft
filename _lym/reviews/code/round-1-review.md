---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/farmserve/release.go:25
    summary: "farmserve composes its own directory name lym-release.aside-* in the install directory, against PATTERN-lym-files (named only by lymdirs), and no start ever sweeps it"
    fix: "In internal/farmserve/release.go delete the asideReleasePattern constant and its comment, and have promotePrevious make its aside directory with os.MkdirTemp(installDir, lymdirs.FarmUpdatePrefix+\"*\"), as releaseStore.store does. removeUpdateLeftovers already removes that prefix with os.RemoveAll, so a cut or failed promotion is then swept at the next start."
    origin: lens:code-affected-set
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/farmserve/release.go:236
    summary: "the newer-serial rule is checked only when a push arrives, so a release that finishes later replaces a newer stored one and the farm downgrades"
    fix: "Make releaseStore.store refuse, under the release lock, a release whose serial is below the stored release's (read with unverifiedRelease(dirs.ReleaseDir())), returning an error. In connection.receivePlugin, after the second verifyPushed, run updates.pushRefusal again with the current updates.releases.running() serial and refuse the push through refusePush when it now refuses (discard the incomingRelease). In updater.swap, compare the stored serial with p.release.manifest.Serial before anything is renamed and return a refusal when the stored one is higher. Sequences to close: (1) release 10 of another lym is pending, release 20 of the running lym arrives and is stored through storeRunningRelease, and the swap then stores 10 over 20; (2) two releases of the running lym, 30 and 20, overlap and 20 finishes last. Add a row to TestFarmReleaseRecords for store refusing a lower serial (unverified: that the row fails without the check)."
    origin: lens:code-correctness
  - id: F3
    severity: MEDIUM
    class: design
    location: internal/farmlisten/repin.go:109
    summary: "a --repin that names the key the farm already pins leaves its mark behind, and the mark later repins the farm back over another machine's repin with no operator asking"
    fix: "Keep the Hello's ReleasePin on heldFarm (a releasePin field set in hub.serve beside takesReleases, under h.mu). Make hub.repin report whether it sent the frame, and in hub.repinHeld, after a successful send, remove Paths.Repin when held.releasePin equals the trusted key. Keep sending the frame in that case, since the Hello's pin may be stale after another hub's repin. Today the farm changes nothing for the pinned key, keeps the connection, and the mark stays until the next Hello; if another machine repins before then, that Hello names its key and this listener sends its own repin. Add a row to TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne: a held farm whose Hello names this key as pinned, MarkRepin then AskRepin, and the mark is gone (unverified: that the row fails without the change)."
    origin: lens:code-correctness
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/farmserve/push.go:113
    summary: "a second holder of the release the farm is already taking is refused as not newer, is never added to updater.blocked, and is not asked again when the first push fails"
    fix: "Add an updater method that, under u.mu, appends c to u.blocked and reports true when the pending update's release has the pushed serial and its build equals the pushed LymSHA256. In connection.takeReleasePush call it before updates.pushRefusal and, when it reports true, call refuseRunsAside with the wording updater.begin uses for an update taken from another caller, then return. giveUp then closes that connection, so its listener pushes again. Today B gets the way forward 'deploy a newer signed lym' and stays down if A drops mid-upload or A's swap fails on a rename or store. Add a row to TestACallerOfAnotherBuildIsGrantedNoRun for this (unverified: that the row fails without the change)."
    origin: lens:code-correctness
  - id: F5
    severity: MEDIUM
    class: design
    location: internal/gatecli/pair.go:813
    summary: "the start script records the stored release as refused without checking that the server that failed is that release's lym, or that the previous binary is the previous record's"
    fix: "In startScriptRun's release branch, record a refusal only when the installed server is the stored release's lym (installed non-empty and named by release_manifest). Change the test at line 813 to take its cut-short path whenever installed is empty or not named by release_manifest, dropping the grep of the update record as a condition: run_previous when the previous binary's SHA-256 is named by release_manifest and its probe passes, otherwise remove_stored with a cause that says the installed server is not the stored release's lym. Before the refuse_release with refuse_previous, also require the previous binary's SHA-256 to be named by the previous record's manifest (add a previous_manifest value in renderStartScript). Cases today: a server killed between swap's two renames leaves no installed lym and the running release's lym as previous, and the script records that good release as refused; after an old hub's script moved the release's lym to the previous path, a failing installed build gets the good release refused. Add a TestStartScript subtest with no installed server, the stored release's lym as previous and a previous record: the previous starts and the update record names nothing (unverified: that it fails without the change)."
    origin: lens:code-correctness
  - id: F6
    severity: MEDIUM
    class: design
    location: internal/farmserve/connection.go:218
    summary: "a repin re-judges only the repinning connection, so old-key hubs keep being granted runs and hubs of the new key stay refused until their connection happens to drop"
    fix: "On a changed pin, have releaseStore.repin signal its watchers (the watch channel store already signals). In serveRuns' watcher goroutine, re-judge the connection's last ReleaseHeld against the current pin: a non-empty key that now differs is refused runs through refuseRuns with the wording releaseStore.take returns, and a connection that had been refused for its key and now matches is closed, so it connects again. Keep the flag that records a key refusal on connection, under c.mu. D4 says a listener whose key differs is refused runs. Add a TestFarmReleaseRecords row with a second connection (unverified: that the row fails without the change)."
    origin: lens:code-correctness
  - id: F7
    severity: LOW
    class: design
    location: internal/farmserve/update.go:494
    summary: "a swap that fails on a rename or store destroys the earlier release fallback, its binary and its record, although the doc says a failed store leaves them as they were"
    fix: "In updater.swap, before keepStoredAsPrevious, move an existing previous-release record directory (and, when keepsOwn, the existing lymfarm.previous) aside under lymdirs.FarmUpdatePrefix names in the install directory; move them back on every failure return and remove them once the store succeeded. keepStoredAsPrevious overwrites R0's record with R1, rename(own, previous) overwrites R0's binary, and restoreOwn with dropCopy then leaves neither."
    origin: lens:code-correctness
  - id: F8
    severity: LOW
    class: scope
    location: internal/farmlisten/update.go:62
    summary: "a dev-stamped listener facing a farm that takes no releases is told it holds no verified release, not that its lym is a dev build (D5)"
    fix: "In hub.update's branch for a farm without Releases, when h.opts.Release is set and not Production, call markBuildDown with buildCause(hello.BuildID, own, lymrelease.DevBuildCause) and send nothing. Add that row beside AFarmThatTakesNoReleasesIsSentNothingWithoutOne (unverified: that it fails without the change)."
    origin: lens:code-scope
  - id: F9
    severity: LOW
    class: scope
    location: internal/farmserve/update_integration_linux_test.go:532
    summary: "the broad test never observes the farm between the repin and the new key's release, so it cannot show the farm offers nothing then (acceptance criterion 2)"
    fix: "In TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn, let the second-key listener join first with the repin mark and no held release (start it on an address from addressBelowEphemeralPorts so it can restart). Once pins(second) holds, assert that storedSerial(t, storedDir) is 0 and that a freshly joined receiver of the second key installs nothing. Then restart the second-key listener holding R3 and keep the existing checks. Unverified: that the new assertions fail against a farm that keeps R1 after the repin."
    origin: lens:code-scope
  - id: F10
    severity: LOW
    class: consistency
    location: pattern/PATTERN-lym-release.md:21
    summary: "the clause that a farm holding a release swaps only to such a release names a subtest whose farm holds no release"
    fix: "Replace TestUpdate's AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild in that bullet with TestACallerOfAnotherBuildIsGrantedNoRun in internal/farmserve, whose farm pins a key, runs a release and refuses an update request and unfit pushes; keep the broad test."
    origin: handler
  - id: F11
    severity: LOW
    class: consistency
    location: internal/lymdirs/dirs.go:59
    summary: "the lymdirs comments on the lock and update prefix do not say the farm now uses them for other places and files"
    fix: "Extend ReleaseInstallLockName's comment to say the farm server takes a lock of this name in its install directory, beside the release directory, around every change of its release records. Extend FarmUpdatePrefix's comment to cover the plugin spool and the staged and set-aside release directories. Extend ReleaseDirName's comment to say the farm keeps its stored release under this name in its install directory."
    origin: lens:code-affected-set
  - id: F12
    severity: NIT
    class: consistency
    location: internal/farmwire/provision.go:24
    summary: "ProvisionState's comment still says it answers a Provision or a caller of another build, and omits a refused release key, push or store"
    fix: "Reword the comment to say ProvisionState is the farm's answer to a Provision, or its word to a caller it grants no run."
    origin: lens:code-affected-set
---

### [BLOCKING] A directory name composed outside lymdirs, never swept

**Location:** `internal/farmserve/release.go:25`, used in `promotePrevious`.

**Issue:** `PATTERN-lym-files` says placed files and directories are named only by `lymdirs`.
`removeUpdateLeftovers` globs only `lymdirs.FarmUpdatePrefix*`,
so an aside directory left by a cut promotion, a failed rename or a failed removal stays in the install directory.
`internal/farmserve/doc.go` says a start removes what an earlier server left of releases it received or stored.

### [MEDIUM] A later-finishing older release replaces a newer one

**Location:** `internal/farmserve/release.go:236` (`store`), with `receivePlugin` in `internal/farmserve/push.go`.

**Issue:** `takeReleasePush` checks the serial when the push arrives.
`receivePlugin` rechecks only the signature, and `begin`, `swap` and `store` check no serial.
A push stored through `storeRunningRelease` while a lower-serial update is pending is overwritten by that update's swap.
D5 requires a serial above the running and pending ones.

### [MEDIUM] A stale repin mark repins the farm with no operator

**Location:** `internal/farmlisten/repin.go:109`, with `hub.repin` in `internal/farmlisten/update.go`.

**Issue:** `repinHeld` passes an empty pinned key, so the mark is removed only at a later Hello that names this key.
The farm does not close the connection when the key is already pinned.
If another machine repins before this listener's next connection, that connection sends the old repin,
and the farm drops the newer key's release and its refused records.
D4 says nothing but an operator's `--repin` replaces the pin.

### [MEDIUM] A concurrent holder of the same release is refused and forgotten

**Location:** `internal/farmserve/push.go:113` (`pushRefusal`).

**Issue:** two listeners that report before either pushes both push serial N.
The second fails the test against the pending serial and never reaches `begin`, which is what records a caller to close once the update ends.
It is told to deploy a newer release, and stays down when the first push fails for a retry cause.

### [MEDIUM] The start script refuses a release it did not probe

**Location:** `internal/gatecli/pair.go:813`, the release branch of `startScriptRun`.

**Issue:** `probe_release "$server"` fails the same way for an absent server, for another build and for the release's lym.
The refuse mode always records the stored release.
The previous binary is used with `-previous` without a check that it is the previous record's lym.
D4 refuses an installed release whose probe fails, and nothing else.

### [MEDIUM] A repin leaves other connections judged by the old pin

**Location:** `internal/farmserve/connection.go:218` (`takeRepin`).

**Issue:** only the repinning connection is closed.
`mismatch` is set only when a connection reports, so an old-key hub keeps its grants,
and a new-key hub refused earlier stays refused after the repin its refusal told the operator to run.
A swap after a new push restarts the server and clears both; a repin with no newer release does not.

### [LOW] A failed swap loses the fallback release

**Location:** `internal/farmserve/update.go:494` (`swap`).

**Issue:** the earlier release's record and binary are overwritten before the store that may fail,
and the rollback removes the record and moves the current binary back.
A later probe failure then has no release to return to.

### [LOW] The dev build is not named to a farm that takes no releases

**Location:** `internal/farmlisten/update.go:62`.

**Issue:** D5 says a dev-stamped listener's down reason names the dev build.
Only `report` reads `Production`; the old-farm branch says the machine holds no verified release.

### [LOW] The broad test does not observe the gap after a repin

**Location:** `internal/farmserve/update_integration_linux_test.go:532`.

**Issue:** the second-key listener joins already holding R3, and the test first waits for R3 to run,
so a farm that kept and offered R1 after the repin could still pass.
`TestFarmReleaseRecords` holds the drop alone.

### [LOW] The PATTERN background names a test that does not hold its clause

**Location:** `pattern/PATTERN-lym-release.md:21`.

**Issue:** `AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild` starts an installed farm with no stored release,
and its listener holds none and sends nothing.

### [LOW] Name comments miss the farm's uses

**Location:** `internal/lymdirs/dirs.go:59`.

**Issue:** `ReleaseInstallLockName` places the lock in the release directory, while the farm takes it beside that directory.
`FarmUpdatePrefix` names only an update's binary, while it now also names spools and release directories.

### [NIT] Stale ProvisionState comment

**Location:** `internal/farmwire/provision.go:24`.

**Issue:** the farm now also sends `ProvisionState` for a release key other than the pin, a refused push and a failed store.
