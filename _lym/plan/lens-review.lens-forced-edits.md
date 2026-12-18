```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens findings, from reading the 12 cards against the code.

- **MEDIUM** — Card 7, offer exchange and key marks. The exchange cannot work as written, for two reasons:
  - `ownOffer` calls `BuildOffer`, which makes the key "as today" through `ensurePeerKey`. Card 4's `DiscoveryKey` records a mark only "when the key file at `KeyPath` did not exist". So a key discovery makes is created before `DiscoveryKey` runs, never gets marked, and the 256 marked-key cap never applies.
  - The dialler is said to send its offer "before it knows the answerer's name, so its key comes from `DiscoveryKey` once the answer names the machine". But `Offer.PublicKey` is the key for the receiving peer (`lymnet/peerengine/offer.go:47-48`), and `BuildOffer` needs `request.Peer` (`MakeOffer` calls `validateMachineName(request.Peer)` and `ensurePeerKey(dirs, request.Peer)`, `offer.go:77-95`). The dialler has no peer name, so it cannot build the offer it must send first.
  - Fix: have the answerer send first, or have each side send its name before its offer. Make `ownOffer` call `DiscoveryKey` before it builds the offer, and say that `BuildOffer` reuses the existing key.
- **MEDIUM** — Card 5, `requireTrust` left with no caller. Card 2 has `BuildOffer` stop refusing on trust, so `MakeOffer` no longer calls `requireTrust`. Card 5 then removes it from `Approve` ("requireTrust leaves it"). Those were its only two callers (`lymnet/peerengine/offer.go:80`, `record.go` `Approve`), so the function is left reachable from no main. `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` fails on it (`cmd/lym/testonlycode_linux_test.go:106`, `PATTERN-test-only-code`). No card deletes it.
  - Fix: list `lymnet/peerengine#requireTrust` under `**Delete:**` on card 5, and move it out of both cards' `Uses`.
- **MEDIUM** — Card 5, packages carried into the root step. The snapshot plan's Shared Decision "packages" keeps the listener's `packages` word. That word's lacking-package lines name `sudo apt-get install --no-install-recommends <packages>` only "until D13 carries them into the peer setup script". Card 5 makes that carry: `approvedPackages` goes to `RootSteps.Packages`, and `LackingRootSteps` names the script. But no card rewords the messages that still tell the operator to install by hand:
  - `lymnet/farmserve#machine.provision`'s lacking-package refusal and its doc comment.
  - `farmserve`'s `doc.go` package sentence.
  - gatecli's pair line (snapshot card 13).
  - They should now name `lym peer start` and the peer setup script it prints.
- **MEDIUM** — Cards 1 and 6, the network module background. `pattern/PATTERN-network-module.md:14` lists the network layer's packages by name ("`farmwire`, `farmlisten`, `peerengine`, `lymrelease`, `sshdest`, `netdirs`, `netlog` and `spawn`"). Cards 1 and 6 add `tailnet` and `peerservice` to `cmd/lym#networkLayerPackages`, but no card edits this background, which then misstates the layer. Card 12's Prosa list leaves it out as well.
- **LOW** — Cards 1, 6 and 7, test mains for the new packages. `PATTERN-network-module` says tests use the module's test main, and every lymnet test package carries a `testmain_test.go` (for example `lymnet/peerengine/testmain_test.go`, `lymnet/farmwire/testmain_test.go`). Card 1 creates tests in `lymnet/tailnet`, and card 7 creates tests in `lymnet/peerservice`. Neither card creates `lymnet/tailnet/testmain_test.go` or `lymnet/peerservice/testmain_test.go`.
- **LOW** — Card 5, `pinHubs`. Its Intent says `pinHubs` "carries the packages beside each port". That needs the offer's per-origin packages as a new parameter, but the bullet `lymnet/peerengine#pinHubs` has no re-sign arrow (rubric "The re-sign arrow"). Add one, for example `func pinHubs(record Record, peer Peer, origins []string, packages map[string][]string, parked string) ([]AcceptedHub, error)`, or state in the Intent that the packages are set in `Approve` after `pinHubs` returns.
- **LOW** — Card 9, the farm modes' doc comment. `-test-listen` and `-test-peer` are added to the peer-service mode. `lymnet/farmserve#RunMode`'s doc comment is where the farm modes and their `-test-` flags are described (`lymnet/farmserve/modes.go` RunMode comment), and card 9 does not list it. Only `refuseUnknownMode` and `doc.go` are covered.
- **LOW** — Cards 7 and 9, seam markers. `lymnet/farmwire_test#TestDecodePairing` carries one `//lym:seam lymnet/farmwire#<Message>` marker per wire message (quarry doc of `lymnet/farmwire/pairing_test.go:38`). The cards add `PeerOffer` and `PeerLink` rows but do not say that the test gains the two markers.
- **LOW** — Cards 1, 6 and 7, functions with no caller yet. `tailnet.Read` (card 1), `hubFactsReader` (card 6) and `Discovery` (card 7) are reached by no main until card 8. Each of those commits breaks `PATTERN-test-only-code` (`cmd/lym/testonlycode_linux_test.go:106`) until card 8 lands. Either wire each one on its own card, or say in the overview that the guard runs only at upkeep.

Tool calls beyond my context:
1. `lym quarry resolve` on the first glyph batch. It printed nothing because my grep filter mismatched, so I re-ran it.
2. `lym quarry resolve` raw output, for the `TestDecodePairing` package, its seam markers, and the `heldRelease` and `sendRelease` signatures, none of which were in my context.
3. `lym quarry resolve` on the remaining glyphs, plus the `farmlive` test package clause and `golang.org/x/term` in `go.mod`, to confirm the names cards 6, 9 and 10 use.
4. Grep for callers of `Approve`, `MakeOffer` and `ReadOffer`, the "trusts no release key" texts, the builders of `farmserve.Host`, and test-main enforcement, since the forced edits outside the cards were not in context.
5. Read the test-only-code guard and the test-main rule, to judge whether functions with no caller and missing test mains fail a guard.
6. Grep the test-main check, the layer list in `PATTERN-network-module.md`, and the docs of `lym machine release trust`, to find stale descriptions the cards leave.
