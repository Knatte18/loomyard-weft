```yaml
lens: row-validity
outcome: reported
```

Row-validity findings:

1. **MEDIUM, card 9, `TestAPeerServiceInstallsOnlyAVerifiedNewerProbedReleaseAndPushesTheOneItHolds`, rows "signed by a key the receiver does not trust" and "serial not above the receiver's": these rows never reach the receiver's checks, so they would pass if those checks broke.**
   - Card 9 has the sender push through `HeldRelease`, which is `lymnet/farmlisten#heldRelease`. That calls `lymrelease.Trusted` and `lymrelease.Verify` against the sender's own trusted key (`lymnet/farmlisten/update.go:94-102`). The sender also pushes only when the serial is above the peer's `ReleaseRunning`.
   - A release the sender cannot verify, or one that is not newer, is never sent. The receiver's `receiveRelease`/`lymrelease.Install` verification and newer-than checks are then never driven, so "installs nothing" holds even with them removed.
   - Key mismatch cannot reach a link at all. `checkOffer` refuses approval between machines that trust different keys (`lymnet/peerengine#checkOffer`), so the two records can never approve each other and no link opens.
   - Fix: pin these refusals at the receiver. Either drop the two rows and name `TestDecide`/`TestInstall` in `lymnet/lymrelease/install_test.go`, which already pin verify and newer, or add a receiver-side row whose sender writes the frames directly.

2. **MEDIUM, card 5, `TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`, row "approved hub names `libssl-dev` … names the peer setup script lacking": the expected result holds with or without the package rule.**
   - The snapshot plan's `LackingRootSteps` (snapshot card 9) also names the peer setup script when its setup record is missing, below `PeerSetupRevision`, or at another port.
   - The row states no peer setup record. With none, the script is named lacking even if `approvedPackages` were ignored.
   - Fix: the row must seed a peer setup record at `PeerSetupRevision` and the recorded port, and a dpkg status holding the base packages. Then `libssl-dev` is the only cause.

3. **MEDIUM, card 11, `TestPeerJoin`: the meeting rows have no listed way to seed a meeting.**
   - `ReadMeetings` reads `peerservice`'s state record, and only `Discovery.link` writes it (card 9). No exported writer is created.
   - From `internal/peercli` the row could only hand-write that record's JSON. PATTERN-test-stand-ins forbids hand-writing another module's records, and no card lists the needed helper.
   - Fix: card 9 creates an exported writer, such as `plan:lymnet/peerservice#RecordMeeting`, which `link` uses. Card 11 lists it under `**Uses:**`.

4. **LOW, card 4, `TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys`, row "a ninth offer from one address drops that address's oldest and leaves its key file": the key-file check is empty as written.**
   - `RecordPending` makes no key for this machine; only `DiscoveryKey` does (card 4's Intent).
   - Offers built with `BuildOffer` on other machines leave no key file here for the dropped peer, so "leaves its key file" passes whatever the code does. The expiry row has the same gap.
   - Fix: each row calls `DiscoveryKey` for the dropped peer before the offer is pushed out, then asserts the file stays.

5. **LOW, card 10, `TestPeerVerbs`, approve-by-code row: the expected code comes from the function under test.**
   - The row wants the confirm text and `pairing_code` to equal `PairingCode` of the two offers. That is the helper the verb calls, so the row passes by construction for the code itself. The test-economy rule says an expected value never comes from the code under test or a helper it shares.
   - Card 3 already pins the derivation against a literal.
   - Fix: assert that both harnesses' confirm texts show the same code, and that it has the 26-character grouped shape. Drop the `PairingCode` call.

6. **LOW, card 10, row "on a machine trusting no key the text names the peer's key and the yes pins it": `newHarness` cannot build such a machine.**
   - `newHarness` always stores a release key through `lymrelease.StoreKey` (`internal/peercli#newHarness`), so every harness trusts its own key.
   - `newHarness` is listed under `**Edit:**`, but the Intent does not say it gains a no-key option.
   - Fix: state the knob, such as a harness option that skips `StoreKey`.

7. **LOW, card 2, `TestPeerVerbs` WSL offer row: a WSL harness with no recorded port is refused before any token is made.**
   - Card 2's `OfferLogin` refuses a serving machine with no recorded `SSHPort`, and the row runs no `lym peer start` and records no port.
   - Fix: the row first runs `lym peer start` on the WSL harness, or seeds `SSHPort`.

8. **LOW, card 7, `Discovery` seams contradict each other for WSL.**
   - "A nil `Status` is a wiring fault that fails loud" conflicts with "in a WSL distribution it … reads no status".
   - The WSL machine in `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` would need a `Status` it never calls.
   - Fix: fail loud on a nil `Status` only off WSL.

9. **LOW, card 7, `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`: the "`machineDirs`-like" helper is not declared.**
   - The test sits in `lymnet/peerservice_test`, which cannot reach `lymnet/peerengine_test#machineDirs`.
   - No `Create` handle declares the helper, and the row needs each machine's release key stored through `netkit`.
   - Fix: declare the helper as a `plan:lymnet/peerservice_test#…` handle.

Further tool calls:
- `lym quarry resolve` of `hubregistry#Records.Record`, `TestDecodePairing`, `netkit#RecordPlugin`, `ReleaseSerial`, `heldRelease`, `sendRelease` and `UpdateProbeBound`, plus a grep of `TestPeerVerbs` approve rows: my context lacked their signatures and whether they exist.
- `lymnet/lymrelease/install.go:74-118` and grep of `heldRelease` in `lymnet/farmlisten/update.go`: my context lacked the install order and the sender's trust filter.
- Grep for `mirrorPlugin` and `RecordPlugin` users: to check whether the release row needs a plugin record. It does not, since a missing record is skipped (`install.go:202-204`).
- Grep of `mirrorPlugin`'s returns: to confirm that skip.
