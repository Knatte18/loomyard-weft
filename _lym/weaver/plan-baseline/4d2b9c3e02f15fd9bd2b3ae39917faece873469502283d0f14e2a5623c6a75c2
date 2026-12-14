# Card 4 — farm-takes-pushed-release

**Create:**
- `plan:internal/farmserve#incomingRelease` -> `type incomingRelease struct`
- `plan:internal/farmserve#connection.takeReleasePush` -> `func (c *connection) takeReleasePush(body []byte)`
- `plan:internal/farmserve#connection.receivePlugin` -> `func (c *connection) receivePlugin(body []byte)`
- `plan:internal/farmserve#releaseStore.store` -> `func (s *releaseStore) store(release *incomingRelease, keepPrevious bool) error`

**Edit:**
- `internal/farmserve#connection`
- `internal/farmserve#connection.control`
- `internal/farmserve#connection.requestUpdate`
- `internal/farmserve#connection.requestLease`
- `plan:internal/farmserve#connection.takeRepin`
- `internal/farmserve#incomingUpdate`
- `internal/farmserve#updater.await`
- `internal/farmserve#removeUpdateLeftovers`
- `internal/farmserve#TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts`
- `internal/farmserve#updater.receive`
- `internal/farmserve#updater.giveUp`
- `internal/farmserve#updater.swap`
- `internal/farmserve#dialer.serve`
- `internal/farmserve#Options`
- `internal/farmserve#Run`
- `internal/farmserve/doc.go`
- `internal/farmserve#TestUpdate`
- `internal/farmserve#TestACallerOfAnotherBuildIsGrantedNoRun`
- `internal/farmserve#TestACallerWhoseUpdateTheFarmCannotReceiveIsClosedWhenTheRetrySpanPasses`

**Uses:**
- `internal/farmserve#updater.begin`
- `internal/farmserve#updater.probe`
- `internal/farmserve#connection.refuseRuns`
- `internal/farmserve#connection.closeAt`
- `internal/farmserve#updateRetryAfter`
- `internal/farmserve#incomingUpdate.add`
- `internal/farmserve#updateRequestBody`
- `internal/farmserve#updaterIn`
- `internal/farmserve#serveUpdatingFarm`
- `internal/farmserve#startUpdatingFarm`
- `internal/farmserve#joinHub`
- `internal/farmserve#checkInstalled`
- `plan:internal/farmserve#releaseStore`
- `plan:internal/farmserve#releaseStore.running`
- `plan:internal/farmserve#releaseStore.hello`
- `plan:internal/farmserve#keepsPrevious`
- `plan:internal/farmserve#updateRecord.refuseRelease`
- `plan:internal/farmwire#ReleasePush`
- `plan:internal/farmwire#FrameReleasePush`
- `plan:internal/farmwire#FrameReleasePushChunk`
- `plan:internal/testkit/releasekit#Release`
- `plan:internal/testkit/releasekit#Hold`
- `plan:internal/testkit/releasekit#Machine`
- `plan:internal/testkit/releasekit#Signer`
- `plan:internal/testkit/releasekit#Pin`
- `plan:internal/testkit/releasekit#Plugin`
- `plan:internal/farmserve#newReleaseStore`

**After:**
- `2-listener-reports-and-pushes`
- `3-farm-pin-and-records`

**Intent:**
The farm swaps its server only to a pushed release that verifies against its pin and is newer than its running and pending release, through today's update path (D4, D5).
It refuses every other update.

`dialer.serve` sets the Hello's `Releases` and passes `releaseStore.hello` the serial of the release the updater takes, 0 while it takes none.
From here on every listener of card 2 reports to the farm and never sends it an `UpdateRequest`.

`connection.requestUpdate` refuses an update request that names another build than the farm's.
It records nothing and sends the refusal through `refuseRuns`: the farm takes a new `lym` only as a release signed by the key it pins and newer than the one it runs.
The way forward is a signed deploy, or this hub's gate runs stay on its machine.
This is the root cause's update path closed: a hub of a build before this change still sends `UpdateRequest` and is refused, whether or not the farm holds a release, since D5 refuses every update that is no verified release.
A request naming the farm's own build is ignored as today.
The doc comments that say a caller of another build updates the server change with it: `Options.BuildID`'s, `Run`'s, and `update.go`'s file comment.
`connection.requestLease`'s doc comment says a caller the farm refused runs is refused at once, the refusal coming from an update request, a key mismatch or a refused push.

`connection.takeReleasePush` takes a `ReleasePush`, once per connection.
A verified release of the running serial whose `LymSHA256` is the farm's build id is the one the farm already runs,
as a second holder's push finds once the first is stored.
For it the farm refuses no run, takes nothing and closes the connection,
so the listener connects again to a Hello naming that release as running.
For any other release it refuses runs of the caller with the cause, through `refuseRuns`, and takes nothing when:
- the release does not verify against the pin, or is of another platform than the farm's, which `lymrelease.Verify` refuses (D4);
- its serial is not above both the running serial and the updater's pending one;
- or the update record names its build or serial as refused.
None of these records a refusal, since the release reached no probe.
A farm with no pin at a push refuses it with the error card 3's `take` kept of its pin write,
or, when no `ReleaseHeld` was read, with the cause that the caller sent no readable release report before its push and that its next connection reports again.
This is a fail-loud guard that takes no test of its own.

A taken push opens an `incomingRelease` on the connection: the signed manifest, the verified manifest and the spool of the plugin tar in the install directory under `lymdirs.FarmUpdatePrefix`, which an ended server's leftovers sweep removes.
`connection.control` routes `FrameReleasePushChunk` to `connection.receivePlugin`, which appends each plugin chunk to that spool in order under the update bound, and drops the release on a chunk out of order or past the bound, closing the connection.
At the plugin's last chunk it unpacks the tar into a `lymtemp` directory with `lymrelease.ExtractPluginTar`, lists it with `lymrelease.DiskTree`, and drops the release when the tree does not hash to the manifest's `PluginTreeHash`.
It verifies the release against the pin once more there, since a repin may have replaced the pin meanwhile, and drops one that fails.
The plugin spool is removed on every drop and at a connection's end before `updater.begin`, and the unpack directory once its tree hash is checked.
So the farm checks each hash and the serial before it keeps the release (D4).

- A verified release whose `LymSHA256` equals the farm's build id is D5's migration: the farm already runs that `lym`, and the listener sends no `lym` chunks.
  At its checked last plugin chunk, `receivePlugin` stores it through `releaseStore.store`, with `keepPrevious` set when `keepsPrevious` holds or the server runs as `lymfarm.previous`.
  So it removes a previous binary that is no earlier release's `lym`, and never the one the server runs.
  The farm then closes the connection, so the listener connects again to a Hello naming that release as running and pushes nothing more.
  A failed store refuses the caller's runs through `refuseRuns`, sent aside, with the cause and the way forward:
  free the install directory of whatever blocks the write, after which the listener pushes again.
  The farm then closes the connection through `closeAt` after `updateRetryAfter`, never at once,
  since the listener would push the plugin tar again about once a second.
- Any other release goes to `updater.begin` with the release's `LymSHA256` as the build, and the `incomingUpdate` it returns points at the connection's `incomingRelease`.
  The lym chunks arrive through `FrameUpdateChunk` and `updater.receive` as today.
  `updater.receive` (through `incomingUpdate.add`'s last chunk) gives the update up when the release's plugin tar has not arrived whole and checked.
  `updater.giveUp` removes the plugin spool with the binary.

`updater.swap`, once the probe of the release's `lym` passes, follows D4's previous rule in this order.
Today's guard holds throughout: the server renames its own binary to `lymfarm.previous` only when it does not already run as it.
1. While `releaseStore.running` names a release, it copies that release's record to the previous-release record.
   A failed copy returns a retry refusal with nothing renamed.
2. It renames its own binary to `lymfarm.previous` under that guard, whether or not a release runs, and the update's binary into the installed path, as today.
   A failed rename also drops the copied record.
3. It stores the pending release through `releaseStore.store`, with `keepPrevious` set when a release ran or the server runs as `lymfarm.previous`.
   Without it, `store` removes `lymfarm.previous` and the previous-release record once the release is written.
   A server running as `lymfarm.previous` on a farm running no release so keeps its own binary, which its runners launch from, and its swapped start removes it.
4. A failed store renames the installed binary back to the update's path and `lymfarm.previous` back to the server's own, drops the copied record and returns a retry refusal.

`releaseStore.store` takes the install lock, verifies the release against the pin it reads there,
and writes it with `lymrelease.WriteRelease` into a staging directory under `lymdirs.FarmUpdatePrefix` in the install directory.
It then moves the release directory aside under that prefix, renames the staging directory into its name and removes the moved one.
A failed second rename moves the old one back, so a failed store leaves the stored release as it was.
A cut between the two renames leaves no stored release, which the start script takes as a cut-short promotion when a previous-release record exists.
`removeUpdateLeftovers` changes to `os.RemoveAll`, so it removes such a directory too.
After the restart the stored release's `LymSHA256` equals the new build id, so the farm runs it.

`connection.takeRepin`, after a key change, gives up the updater's pending update whose release does not verify against the new pin, while `updater.await` has not begun its swap.
A swap under way is stopped by `releaseStore.store`'s own verify, as any failed store is.
A probe that fails records the release's build and serial through `updateRecord.refuseRelease` (D4).
The caller's refusal is the same cause it is today, so its holders read it in the next Hello's `ReleaseRefusals`.

`internal/farmserve/doc.go`'s `# Update` section is rewritten: updates arrive only as pushed releases, with the refusals above, the previous rule and the migration store.
Its line that a caller of another build asks for an update by SHA-256 goes.

Tests:
- `TestACallerOfAnotherBuildIsGrantedNoRun` (tier0) builds its updater through `updaterIn`, so it holds a store.
  Its refused-update row becomes `AnUpdateRequestOfAnotherBuildIsRefusedAndNamesTheRelease`:
  the lease is refused, and the provision state names the release way forward with nothing recorded in the update record.
  New rows: a push signed by another key than the pin, a push whose serial is below the running one and a push of a refused serial are each refused runs with its cause, and no update is begun.
  A push whose plugin tar does not hash to the manifest's tree hash closes the connection with no update begun and no release stored.
  The same-build and no-SHA-256 rows stay. It adds under 0.5 seconds to one tier0 run.
- `TestACallerWhoseUpdateTheFarmCannotReceiveIsClosedWhenTheRetrySpanPasses` (tier0) begins its update through `updater.begin` directly, as its sibling tests do, since `requestUpdate` no longer begins one.
- `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` (tier1) gives its updater a store from `newReleaseStore(installDir, id)`, `id` the SHA-256 of a file of its own.
  Through a `releasekit` machine whose `Dirs.State` is the install directory, it pins a signer and stores that signer's release of the file, so `releaseStore.running` names it.
  It attaches to the begun update an `incomingRelease` of a higher serial for its probe script, whose plugin tar arrived whole and checked.
  The swap then reaches the failing rename of its absent own binary, and the retry close the test awaits.
- `TestUpdate` (tier1): its listeners already hold releases signed by one shared machine key (card 2), so the farm pins that key from the first `ReleaseHeld` and each update now travels as a push.
  - `ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen` gives its two listeners releases of one signer, the dirty release's serial above own's.
    In place of its `checkInstalled` call it checks that the installed server hashes to the dirty build and that `lymfarm.previous` hashes to own's release, kept with its previous-release record.
    `checkInstalled` stays for the subtests whose farm ran no release.
    Its wait for the second hub's down cause `takes this hub's build once its active runs end` becomes a wait for the push's cause, the farm taking this machine's release.
  - The probe-refusal subtests check that the update record holds the refused release's build and serial.
  - `AServerStartedAsThePreviousBinaryPutsTheUpdateAtTheInstalledPathAndServesTheNextRun` starts the farm as `lymfarm.previous` holding a stored release whose `lym` it is.
    It checks that the pushed newer release lands at the installed path and serves.
    In place of its `checkInstalled` call it checks that the installed server hashes to the pushed build and that `lymfarm.previous` stays with its previous-release record.
  - `AnUpdatedServerWhoseStartProbesFailPutsThePreviousBackWhichServesTheNextRun` starts the farm on a stored release (build A, serial 1) and pushes serial 2 of the failing build.
    It checks that the swapped start puts A back with its release record as the stored one, and that the update record names serial 2's build and serial.
    A refused serial is not pushed again, so its wait for the start-probe failure reads the listener's down reason in place of the farm's down cause.
    The listener it restarts afterwards holds a release of own's build at serial 1.
  - The new subtest `AnUpdateOfAFarmRunningNoReleaseKeepsNoPreviousBinary` pushes a release to a farm whose installed server is no release.
    It checks that `lymfarm.previous` is gone once the swap is made.
  - The card-2 subtest `AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild` holds unchanged, now against a farm that refuses old updates.
  The migration store is driven by card 5's broad test, whose farm starts on its first release's `lym`.

**ImpactSummary:** the farm's update intake in `internal/farmserve` moves from `UpdateRequest` to release pushes behind the same updater; every connection's Hello now says it takes releases; the doc comments on the old update path follow; the farmserve update tests follow; no package outside `farmserve` changes.

**Commit:** 4: Swap the farm only to a pushed release verified against its pin
