## Batch 01-release-wire-names, attempt 1

The names exist now: frames 21-24, ReleaseHeld, ReleasePush, Repin, ReleaseRefusal, the Hello's appended fields,
RefuseReleaseMode, RefusePreviousFlag, FarmPreviousReleaseDirName and FarmRepinMarkName.
internal/farmwire/doc.go already states that a farm setting Releases refuses every UpdateRequest; later cards build that behaviour.
The gate runs a comment lint over the diff (lym loom lint-comments --base <sha>) that rejects long or mid-sentence-wrapped comment lines.

Reads:
- `internal/farmwire/messages.go`: Frame type constants, the Hello and every message struct, the release ones included
- `internal/farmwire/pairing.go` lines 16-60: Start script constants: modes, mode flags, probe exit codes
- `internal/farmwire/doc.go` lines 105-165: Update, Release, Frozen messages and Start script sections
- `internal/lymdirs/dirs.go` lines 520-560: The farm install directory's file and directory names

## Batch 02-listener-reports-and-pushes, attempt 1

A listener pushes only to a farm whose Hello sets Releases; markDown sets Down before the push, and only a new connection clears it,
so a farm that stores a pushed release without restarting must close the connection.
The listener records its refusal and other-pin causes before it sends ReleaseHeld.
setReleaseDown with an empty cause falls back to heldFarm.pinDown, so an offer never clears the other-pin cause.
Added lymrelease.StoreKey (not a card target): releasekit.OwnKey writes the key through it, as PATTERN-test-stand-ins requires.
releasekit's default machine records no plugin, so an offered release naming the installed lym reads as already installed and draws no fetch.
A fake farm's conn.Receive has no deadline: a row awaiting a frame that never comes hangs for the whole test binary timeout.
TestTheInstalledPluginsRecordingMatchesClaudeCode (tier3) was compiled but never run, so claude plugin install with no login is still unverified.

signature change: plan:internal/farmlisten_test#receivePush: (t *testing.T, conn *farmwire.Conn) (farmwire.ReleaseHeld, []byte, []byte) -> (t *testing.T, conn *farmwire.Conn, afterPlugin func()) (farmwire.ReleaseHeld, []byte, []byte) (a push without lym has no last frame, so the row must stop the listener once the plugin tar is whole)

Reads:
- `internal/farmlisten/update.go`: update, report, repin, heldRelease, buildCause, farmRefusedCause, markDown and the push senders
- `internal/farmlisten/update_test.go`: greetAs, receiveMessage, receiveBinary, receivePush and the listener's release rows
- `internal/testkit/releasekit/releasekit.go`: Signer, Machine, OwnKey, Pin, Plugin, Release, Hold, RecordPlugin and ProbedCommit
- `internal/farmserve/update_integration_linux_test.go` lines 60-200: releaseMachine, holding, startUpdatingFarm, serveUpdatingFarm, joinHub, farmOf and checkInstalled
- `internal/farmlisten/accept.go` lines 60-240: heldFarm, serve, control's frame switch and greet
- `internal/farmwire/messages.go` lines 60-200: release frame types, Hello's release fields, ReleaseRefusal, ReleaseHeld, ReleasePush and Repin

## Batch 03-farm-pin-and-records, attempt 1

The farm's release records are in internal/farmserve/release.go (releaseStore, RefuseStoredRelease, keepsPrevious).
Left for card 4: the Hello's Releases is unset, dialer.serve passes a pending serial of 0, connection.pinFailure is
written and never read, and nothing writes the previous-release record (lymdirs.FarmPreviousReleaseDirName) on a swap.
Left for card 5: releaseStore.watch registers a watcher and nothing signals it yet.
updaterIn builds its store with an empty build id; a test that needs running() replaces u.releases.
A crash inside a promotion can leave a lym-release.aside-* directory in the install directory, which nothing sweeps.
The comment lint also fails a line wrapped mid-sentence, not only a long one.

Reads:
- `internal/farmserve/release.go`: releaseStore: running, hello, take, repin, watch, dropPrevious; RefuseStoredRelease, promotePrevious, keepsPrevious
- `internal/farmserve/update.go` lines 64-145: updateRecord, refusedBuild with Serial, refuse, refuseRelease, changeUpdateRecord, writeUpdateRecord
- `internal/farmserve/update.go` lines 170-535: updater with releases, begin, receive, await, connected, swap, probe, restorePrevious
- `internal/farmserve/connection.go` lines 20-235: connection fields, control's frame switch, takeReleaseHeld, takeRepin, requestUpdate, refuseRuns
- `internal/farmserve/dial.go` lines 185-210: dialer.serve, which fills the Hello
- `internal/farmserve/release_test.go` lines 20-65: test helpers encodedKey, pinRelease, storeRelease, farmFrame, storedSerial
- `internal/farmserve/update_test.go` lines 55-80: updaterIn

## Batch 04-farm-takes-pushed-release, attempt 1

The farm now sets Hello.Releases and takes a new lym only as a push (internal/farmserve/push.go).
releaseStore.store is the one place a pushed release becomes stored, from the migration store and from updater.swap;
it signals no watcher yet, so releaseStore.watch still never fires.
A push refused because its serial is not above the pending one leaves that caller refused until its next connection,
which the restart after the swap forces; it is not added to updater.blocked.
Integration helpers changed: releaseMachine(t, lym, serial), startUpdatingFarm(t, installed, callerBinary, serial),
new storeOnFarm(t, installDir, lym, serial) and farmHolding(build, serial).
A farm that runs own's lym stores the pushed release and closes the connection, so wait with farmHolding before leasing.

Reads:
- `internal/farmserve/push.go`: incomingRelease, verifyPushed, pushRefusal, takeReleasePush, receivePlugin, storeRunningRelease, takeReleaseUpdate
- `internal/farmserve/release.go` lines 90-365: releaseStore: running, hello, take, repin, store, keepStoredAsPrevious, watch, dropPrevious
- `internal/farmserve/update.go` lines 175-540: updater: begin, receive, await, pendingSerial, dropUnpinned, giveUp, connected, swap
- `internal/farmserve/connection.go` lines 20-240: connection fields, serveRuns, control's frame switch, takeReleaseHeld, takeRepin, requestUpdate
- `internal/farmserve/update_integration_linux_test.go` lines 60-250: releaseMachine, storeOnFarm, startUpdatingFarm, serveUpdatingFarm, joinHub, farmOf, farmHolding, checkKeptPrevious
- `internal/testkit/releasekit/releasekit.go`: Signer, Machine, OwnKey, Pin, Plugin, Release, Hold

## Batch 05-farm-offers-release, attempt 1

The farm offers its running release (internal/farmserve/offer.go), and releaseStore.store now signals releaseStore.watch.
The start script keeps a held release and records a failed one through `lym farm refuse-release`.
joinHub in update_integration_linux_test.go now takes optional listener option changes.
A listener's directory for its repin mark does not exist before the listener starts, so a test that writes the mark makes it first.
tier2, tier3 and tier4 did not run for these cards.

Reads:
- `internal/farmserve/offer.go`: offerRelease, sendRelease and sendReleasePart
- `internal/farmserve/release.go` lines 90-300: releaseStore running, hello, take, repin and store
- `internal/gatecli/pair.go` lines 650-920: startScriptRun and renderStartScript, the held-release branch included
- `cmd/lym/farm.go` lines 75-215: runFarm's doc comment, its dispatch and farmRefuseReleaseCommand
- `internal/gatecli/pair_integration_linux_test.go`: startScriptRig, the release helpers and TestStartScript
- `internal/farmserve/update_integration_linux_test.go` lines 60-420: releaseMachine, startUpdatingFarm, joinHub, farmOf, farmHolding and the release's end-to-end test

## Batch 07-repin-from-start, attempt 1

The repin lives in internal/farmlisten/repin.go (MarkRepin, AskRepin, hub.answerRepin, hub.repinHeld).
heldFarm.takesReleases is new, so a repin goes only to a farm whose Hello sets Releases.
`lym gate farm start --repin` also refuses while another start holds the start lock; the mark is already written by then.
hub.provision now refuses the waiting leases of a farm it sends no Provision, with causeRefusal's wording.
tier2, tier3 and tier4 did not run for these cards.

Reads:
- `internal/farmlisten/repin.go`: MarkRepin, AskRepin and the listener's handling of a repin request
- `internal/farmlisten/socket.go` lines 126-215: serveClient: the first message's dispatch and the lease checks
- `internal/farmlisten/update.go` lines 31-219: update, report and repin
- `internal/farmlisten/relay.go` lines 74-160: lease, causeRefusal, newRelay and forget
- `internal/farmlisten/provision.go` lines 140-210: hub.provision, with the refusal of waiting leases
- `internal/gatecli/farmssh.go` lines 508-650: farmStartCmd and runFarmStart with --repin

## Batch 08-release-docs-and-pattern, attempt 1

Card 8 is prose only. The card gate ran tier0; tier1-4 did not run.

Reads:
- `docs/gate-farm.md` lines 88-105: What a start runs and fetches, with and without a held release
- `docs/gate-farm.md` lines 397-405: How the farm updates its own server: release, pin, repin and the down reason
- `docs/overview.md` lines 1298-1315: Overview's farm start, swap rule and release install sentences
- `pattern/PATTERN-lym-release.md`: The release install rule, the tests that hold each clause and what lies outside it
