```yaml
lens: row-validity
outcome: reported
```

Row-validity review of the peer-link plan, cards 1–10. One finding is BLOCKING: card 9's `TestWriteFarmMachineSetup` change misses steps that will fail.

**BLOCKING**
1. **Card 9, `TestWriteFarmMachineSetup`: three later steps break and the card doesn't name them.** The card only says the re-pair step "now expects the hub kept in both farm machines' records". With the one-farm rule gone, hubA stays listed on the first farm machine, so these later steps fail:
   - After the re-pair, `pairedFarmDestination` is still expected to return `otherDestination` (`internal/gatecli/farm_test.go:771-773`). It will refuse "2 farm machines are paired" instead.
   - The two-machine step that adds hubB (`farm_test.go:776-782`) shifts.
   - The "hub dir gone" step (`farm_test.go:784-790`) expects `destination`; hubA is removed, so only hubB's farm machine counts.
   - The card's gate runs this tier0 test, so the card fails as written. Its Intent needs to rewrite these `pairedFarmDestination` expectations too.

**MEDIUM**
2. **Card 10's policy-change steps can't be done with card 7's `farmkit#PolicyFlags`.**
   - `PolicyFlags(t, policy) []string` writes a file and returns only the `-test-policy` flag, not the file's path. Card 10 changes the server's policy between gate calls: another origin, peer unnamed, serving off while a blocking run holds the slot, revoke on the server.
   - The serving-off step requires the first run to finish on the farm, so the server can't be restarted. Rewriting the file in place is the only way, and the test has no handle on it.
   - Restarting for the other steps would need `killServer` and `farmRig.reconnect`, since the listener refuses a second farm. Card 10's Uses lists `farmRig.connect` only.
   - Fix: `PolicyFlags` returns the path (or a rewrite function), and card 10 rewrites the file in place.
3. **Card 7's `TestRun` path assertions break, and the Intent doesn't say so.** `pairingKey` renames stored files to `<peer>--<hub>.json`. `TestRun` subtests open `lymdirs.FarmPairingsDirName/"hub.json"` directly (`internal/farmserve/serve_test.go` around lines 290 and 386, in "APairingIsStoredPrivatelyAndReplacedByItsHubsNext" and its neighbour). The Intent only mentions the new row and `pairingJSON` naming peer and origin; it should state the expected file name change.
4. **Card 7's new `TestRun` row asserts a log line with no way to capture it.** `TestRun` (package `farmserve_test`, `serve_test.go:204`) has no log capture, and `loadPairings` warns through `logger`. The card lists no capture helper; `internal/testkit/logcapture` exists and isn't in Uses. As written, the "start's log names the approvals" assertion can't be made.
5. **Card 3's `TestPeerVerbs` `list` row can't reach the hub branch through the listed seams.** The row runs `list` "inside a hub fixture whose `gate.farm.peers` names an unapproved machine". The `deps` seams the card lists are dirs, machine name, farm-user check, `inTent` and strand env. None gives the working directory or hub location, so the `gateslot.LoadConfig` branch is unreachable. A hub fixture (`hubforge.CopyHub`) is also unusual for a tier0 test estimated at about 1 second.
6. **Card 9 / card 10: how the tests write the sender record is unstated.**
   - `peerengine#Approve` needs an offer token from `MakeOffer`, and both refuse on a machine that trusts no release key (card 1).
   - `sshPairing` (`pair_integration_linux_test.go:707`) and card 10's two-entry step need a release key or pin in the test's state home, plus a second `Dirs` that makes the offer.
   - Neither card lists the `lymrelease` or `releasekit` helpers for this, so the claim that existing tier1 farm tests "stay admitted as today" rests on an unplanned helper.

**LOW**
7. **Card 8 pins the mirror rule only end to end, and loosely.** `TestDownReason` (`farmlisten/state_test.go:18`) covers the rendered text only. `hub.control` sets `RefusedSince` on a new refusal, keeps it while the same one repeats, and clears it when the refusal empties. No tier0 row reaches that. Card 10 asserts only that `RefusedSince` is present, so a regression that resets the time on every report would pass.
8. **Card 5's "names neither, decodes with both empty" row repeats existing rows.** Every current `TestDecodePairing` row (`farmwire/pairing_test.go:64`) already decodes a pairing with neither field. Only the half with peer and origin set adds coverage.
9. **Card 7's `TestScheduler` row needs a helper the card doesn't list.** `answerLog.ask` (`scheduler_test.go:56`) passes `peerShare{}`, which has no cap. The cap-1 row needs requests carrying two peers' shares, so it needs an ask variant that takes a share.
10. **Card 9's `TestFarmBar` rows need a new column the card doesn't mention.** The table (`farmroute_test.go:58-83`) builds `execution` without the new `peer` field. A `peer farmcore.PeerChoice` column is needed for the `PeerNoneApproved` and `PeerSSHUnmatched` rows to reach `BarNoPeer`.
11. **Card 10 could be a subtest rather than a new top-level test.** It builds its own `newFarmRig` (lym build plus a heavy tree hold) beside `TestFarmLeaseFlowsOnOneLiveFarm`, which already holds one live farm with subtests. Because its steps change the farm on/off switch, the server policy and both records, a separate rig is defensible. The card should state that reason instead of only "a new top-level test since no existing farm test drives approvals".

Tool calls made:
1. Grepped for the named tests and helpers, their packages, and `StateHomeEnv`: to confirm each target exists and which package it is in.
2. Read the `TestFarmBar` table and `farmserve`'s `options` and `TestRun`: to check how the rows build `execution` and the server.
3. Grepped `TestRun`'s subtests for pairing-file paths and listed the testkit kits: to check the `<peer>--<hub>` rename and whether log capture exists.
4. Found the farm tier1 callers and read `farm_test.go:755-800`: to check what removing the one-farm rule does to the existing steps.
5. Read `TestFarmPair` (`pair_integration_linux_test.go:725-800`): to check whether card 9's barred pair breaks its assertions.
6. Grepped `TestFarmPair`'s later assertions for start-line text: none found, so no finding there.
