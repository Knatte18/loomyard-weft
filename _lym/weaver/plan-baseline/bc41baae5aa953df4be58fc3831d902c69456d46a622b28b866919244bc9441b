# Card 5 — farm-offers-release

**Create:**
- `plan:internal/farmserve#connection.offerRelease` -> `func (c *connection) offerRelease(held farmwire.ReleaseHeld)`
- `plan:internal/farmserve#connection.sendRelease` -> `func (c *connection) sendRelease(body []byte)`
- `plan:internal/farmserve#TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` -> `func TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn(t *testing.T)`

**Edit:**
- `plan:internal/farmserve#connection.takeReleaseHeld`
- `internal/farmserve#connection.control`
- `internal/farmserve#connection`
- `internal/farmserve#dialer.serveRuns`
- `plan:internal/farmserve#releaseStore.store`
- `internal/farmserve/doc.go`

**Uses:**
- `internal/lymrelease#ReadPin`
- `plan:internal/farmserve#releaseStore.watch`
- `plan:internal/farmserve#releaseStore.running`
- `internal/farmwire#ReleaseOffer`
- `internal/farmwire#ReleaseFetch`
- `internal/farmwire#ReleaseChunk`
- `internal/farmserve#serveUpdatingFarm`
- `internal/farmserve#joinHub`
- `internal/farmserve#buildOf`
- `internal/farmserve#checkRuns`
- `internal/testkit/farmkit#StartOnFreePort`
- `internal/testkit/farmkit#WaitState`
- `internal/testkit/lymbin#BuildWithLDFlags`
- `internal/testkit/lymbin#StartFarm`
- `internal/testkit/lymbin#InstallFarm`
- `plan:internal/testkit/releasekit#Signer`
- `plan:internal/testkit/releasekit#Machine`
- `plan:internal/testkit/releasekit#OwnKey`
- `plan:internal/testkit/releasekit#Pin`
- `plan:internal/testkit/releasekit#Plugin`
- `plan:internal/testkit/releasekit#Release`
- `plan:internal/testkit/releasekit#Hold`
- `plan:internal/testkit/releasekit#RecordPlugin`
- `plan:internal/testkit/releasekit#ProbedCommit`

**After:**
- `2-listener-reports-and-pushes`
- `3-farm-pin-and-records`
- `4-farm-takes-pushed-release`

**Intent:**
Once it runs a release's `lym`, the farm offers that release to every connected listener whose machine holds no verified release of that serial.
It sends the parts only to a listener that asks for them (D4).

`connection.takeReleaseHeld`, after the pin rule of card 3, keeps the `ReleaseHeld` on the connection and calls `offerRelease` with it.
`releaseStore.store` signals each release it stores, without blocking, on the channels `releaseStore.watch` returns.
`dialer.serveRuns` watches it, and on each signal calls `offerRelease` again with the connection's last `ReleaseHeld`,
and calls nothing before the first.
So a listener connected while the migration store makes a release running is offered it with no reconnect (D4).

`offerRelease` offers when `releaseStore.running` names a release whose serial is above the `ReleaseHeld`'s, 0 included.
It skips the offer when the listener's key is non-empty and differs from the pin.
A listener holding a newer release than the one the farm runs is offered nothing: it cannot install an older one, and its own push or its refusal decides its down reason (card 2), which an offer's verdict would otherwise overwrite.
`offerRelease` sends a `ReleaseOffer` of the stored manifest and signature alone, aside, since a send can block on the peer.
This replaces the build-id test for offering: a listener whose `lym` already matches the farm's but whose machine holds no verified release is offered it too.
lymrelease's `Decide`, which the listener runs, decides whether anything is written (D6), so a dev-stamped or other-platform listener costs one manifest per connection.
A farm that runs no release offers nothing, and so does one whose stored release is not its running `lym` (D4).

`connection.control` routes `FrameReleaseFetch` to `sendRelease`.
It sends the plugin tar of the release directory and the running binary (`Options.RunnerBinary`) as `ReleaseChunk` frames of parts `ReleasePartPlugin` and `ReleasePartLym`, each in order from offset 0 with its last chunk marked.
It sends only when the fetched serial is the running one, aside, under the dialer's running group.
A fetch of any other serial is logged and dropped, and the listener's fetch bound abandons it.

`internal/farmserve/doc.go`'s `# Release` section gains the offer, its repeat when a release is stored, and the fetch.

Test `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` (tier1), the record's broad test (acceptance criterion 2), drives a real server started through `lymbin.StartFarm` and in-process listeners from `farmkit`, each with a `releasekit` machine.
Every release's `lym` is built through `lymbin.BuildWithLDFlags`, stamped with `buildinfo.Channel` set to `buildinfo.ChannelProduction`.
A further serial's `lym` is that build with bytes appended through `buildOf`.
Each manifest names `releasekit.ProbedCommit` of its `lym`, so a receiver's probe passes.
Each listener past the first joins through `joinHub` under a hub name of its own.
In order, one farm throughout:
1. The farm starts, through `lymbin.InstallFarm`, on R0's `lym` with no pin.
   Its first listener, the signer's, starts unlinked, with `FarmBinary` R0's `lym`, so it pins nothing.
   A pinning listener joins through `joinHub`: a machine holding only the signer's pin (`Pin`), and an older `lym`.
   The farm pins the signer's key from it (D4's first linked listener).
   Once `lymrelease.ReadPin` reads that pin in the install directory, the first listener restarts with its own key (`OwnKey`) holding R0, serial 5.
   The farm stores R0 with no restart (D5's migration store);
   its server process is the one started, and its Hello names running serial 5.
   The pinning listener, still connected, installs R0: its `lym` hashes to R0's.
   The signer's listener then restarts holding R1, serial 10, whose `lym` differs: the farm takes the push and swaps.
   The installed server hashes to R1's `lym`, `lymfarm.previous` hashes to R0's with R0 as the previous-release record, the install directory's pin names the key, the Hello names running serial 10, and `checkRuns` passes.
2. A receiver joins through `joinHub`, which takes its `releasekit.Machine`: state and credential directories of its own holding only the pin (`Pin`) and an installed-plugins record naming the plugin (`RecordPlugin`), and an older `lym`.
   It is offered R1 and installs it.
   Its `lym` hashes to R1's, its plugin cache directory holds the plugin's file, and its release directory holds R1's manifest (D1, D6).
3. A second receiver, joined the same way with a machine holding the pin and an installed-plugins record naming the plugin (`RecordPlugin`), whose `lym` already equals R1's but whose plugin cache directory holds other content and whose release directory is empty, is offered R1 and installs it.
   Its plugin cache matches and its release record is R1's (D4, D6; the record's case of a matching farm server and a differing install).
4. A listener of another key, holding a release that key signed with serial 30, is down with both keys named, and the farm still runs R1.
   A pinned listener holding R0, serial 5, below the running one, pushes nothing.
   A listener with no release and another `lym` connects, and the farm and the first receiver are unchanged (D4, D5).
5. The signer's listener restarts holding R2, serial 20, whose `lym` fails the farm's probe (a script printing another handshake version).
   The farm refuses it.
   On the listener's next connection the Hello names serial 20 refused, no second push arrives, and the listener's down reason names the farm's refusal and its cause.
   The farm still runs R1.
6. A listener of a second key, with the repin mark of card 2 in its farm directory and holding R3, serial 30, signed by that key, connects.
   The farm's pin becomes the second key, its release directory no longer holds R1, and its update record holds no refused entry.
   The first receiver, reconnecting, is offered nothing, and its release directory still holds R1.
   The second key's listener then pushes R3 and the farm swaps to it and offers it (D4's repin).
It replaces no existing test: `TestUpdate` keeps the update path's hold, refusal and previous-binary subtests, and this test the release's whole route.
The record's start of the farm by a hub without a release, which changes nothing, is `TestStartScript`'s `AFarmHoldingAReleaseRunsItsInstalledServerAndFetchesNothing` (card 6), since the start script runs only on `internal/gatecli`'s start-script rig.

**ImpactSummary:** two new connection handlers in `internal/farmserve` and one changed one, and the release store gains a change signal the connection serve loop watches; the listener's existing offer and fetch code is their only peer; no other caller changes.

**Commit:** 5: Offer the running release to every listener that lacks it
