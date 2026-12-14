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
- `internal/farmserve#incomingUpdate`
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
- `internal/farmserve#updater.await`
- `internal/farmserve#updater.probe`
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

`connection.takeReleasePush` takes a `ReleasePush`, once per connection; it refuses runs of the caller with the cause, through `refuseRuns`, and takes nothing when:
- the release does not verify against the pin, or is of another platform than the farm's, which `lymrelease.Verify` refuses (D4);
- its serial is not above both the running serial and the updater's pending one;
- or the update record names its build or serial as refused.
None of these records a refusal, since the release reached no probe.
A farm with no pin at a push has failed to write the pin the listener's `ReleaseHeld` named, which is read only after that frame; it refuses the push with the write's cause, a fail-loud guard that takes no test of its own.

A taken push opens an `incomingRelease` on the connection: the signed manifest, the verified manifest and the spool of the plugin tar in the install directory under `lymdirs.FarmUpdatePrefix`, which an ended server's leftovers sweep removes.
`connection.control` routes `FrameReleasePushChunk` to `connection.receivePlugin`, which appends each plugin chunk to that spool in order under the update bound, and drops the release on a chunk out of order or past the bound, closing the connection.
At the plugin's last chunk it unpacks the tar into a `lymtemp` directory with `lymrelease.ExtractPluginTar`, lists it with `lymrelease.DiskTree`, and drops the release when the tree does not hash to the manifest's `PluginTreeHash`.
So the farm checks each hash and the serial before it keeps the release (D4).

- A verified release whose `LymSHA256` equals the farm's build id is D5's migration: the farm already runs that `lym`, and the listener sends no `lym` chunks.
  At its checked last plugin chunk, `receivePlugin` stores it through `releaseStore.store` with `keepPrevious` from `keepsPrevious`, which removes a previous binary that is no earlier release's `lym`.
  The farm then closes the connection, so the listener connects again to a Hello naming that release as running and pushes nothing more.
- Any other release goes to `updater.begin` with the release's `LymSHA256` as the build, and the `incomingUpdate` it returns points at the connection's `incomingRelease`.
  The lym chunks arrive through `FrameUpdateChunk` and `updater.receive` as today.
  `updater.receive` (through `incomingUpdate.add`'s last chunk) gives the update up when the release's plugin tar has not arrived whole and checked.
  `updater.giveUp` removes the plugin spool with the binary.

`updater.swap`, once the probe of the release's `lym` passes, follows D4's previous rule.
It keeps its own binary as `lymfarm.previous`, with the running release's record copied to the previous-release record, only when `releaseStore.running` names a release.
Otherwise it removes `lymfarm.previous` and the previous-release record.
It then stores the pending release through `releaseStore.store` before it returns the binary to restart as.
After the restart the stored release's `LymSHA256` equals the new build id, so the farm runs it.
A probe that fails records the release's build and serial through `updateRecord.refuseRelease` (D4).
The caller's refusal is the same cause it is today, so its holders read it in the next Hello's `ReleaseRefusals`.

`internal/farmserve/doc.go`'s `# Update` section is rewritten: updates arrive only as pushed releases, with the refusals above, the previous rule and the migration store.
Its line that a caller of another build asks for an update by SHA-256 goes.

Tests:
- `TestACallerOfAnotherBuildIsGrantedNoRun` (tier0) builds its updater through `updaterIn`, so it holds a store.
  Its refused-update row becomes `AnUpdateRequestOfAnotherBuildIsRefusedAndNamesTheRelease`:
  the lease is refused, and the provision state names the release way forward with nothing recorded in the update record.
  New rows: a push signed by another key than the pin, a push whose serial is not above the running one and a push of a refused serial are each refused runs with its cause, and no update is begun.
  A push whose plugin tar does not hash to the manifest's tree hash closes the connection with no update begun and no release stored.
  The same-build and no-SHA-256 rows stay. It adds under 0.5 seconds to one tier0 run.
- `TestACallerWhoseUpdateTheFarmCannotReceiveIsClosedWhenTheRetrySpanPasses` (tier0) begins its update through `updater.begin` directly, as its sibling tests do, since `requestUpdate` no longer begins one.
- `TestUpdate` (tier1): its listeners already hold releases signed by one shared machine key (card 2), so the farm pins that key from the first `ReleaseHeld` and each update now travels as a push.
  - The probe-refusal subtests check that the update record holds the refused release's build and serial.
  - `AServerStartedAsThePreviousBinaryPutsTheUpdateAtTheInstalledPathAndServesTheNextRun` starts the farm as `lymfarm.previous` holding a stored release whose `lym` it is.
    It checks that the pushed newer release lands at the installed path and serves.
  - `AnUpdatedServerWhoseStartProbesFailPutsThePreviousBackWhichServesTheNextRun` starts the farm on a stored release (build A, serial 1) and pushes serial 2 of the failing build.
    It checks that the swapped start puts A back with its release record as the stored one, and that the update record names serial 2's build and serial.
  - The new subtest `AnUpdateOfAFarmRunningNoReleaseKeepsNoPreviousBinary` pushes a release to a farm whose installed server is no release.
    It checks that `lymfarm.previous` is gone once the swap is made.
  - The card-2 subtest `AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild` holds unchanged, now against a farm that refuses old updates.
  The migration store is driven by card 5's broad test, whose farm starts on its first release's `lym`.

**ImpactSummary:** the farm's update intake in `internal/farmserve` moves from `UpdateRequest` to release pushes behind the same updater; every connection's Hello now says it takes releases; three doc comments follow; the farmserve update tests follow; no package outside `farmserve` changes.

**Commit:** 4: Swap the farm only to a pushed release verified against its pin
