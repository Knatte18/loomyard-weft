```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change a card makes, I traced what else reads or asserts it, and which cards cover that set.

## Per change: the affected set and the cards that cover it

1. **`MakeOffer` / `ReadOffer` stop refusing when there is no release key; `Offer` gains hubs, `ssh_user`, `ssh_port` and an optional `release_key` (card 2).**
   - Set: the `MakeOffer` and `ReadOffer` callers in `peerengine_test.go` (60, 76, 153, 187), `setup_integration_test.go:23,49`, `farmserve/sshd_integration_linux_test.go:44,64`, `farmkit/peers.go:138` (`setPeers`), and `peercli/verbs.go:140` (`runOffer`).
   - Production way-forwards that still name trust as a pairing prerequisite: `peercli/list.go:28-30` (`unlinkedWayForward`) and `gatecli/farmpeer.go:119-123` (`peerCause`).
   - Test asserting that text: `peercli/cli_test.go:333`.
   - Doc: `docs/gate-farm.md:155-157`.
   - Covered: cards 2, 5 and 13 cover the tests, `runOffer` and the doc. No card covers `unlinkedWayForward`, `peerCause` or `cli_test.go:333`.
2. **`Approve` drops `requireTrust` and changes its trust rule (card 5).**
   - Set: `peerengine_test.go:134-160`, `farmkit/peers.go:144` (`setPeers`), `sshd_integration_linux_test.go:70`, `setup_integration_test.go:34`, and `peercli` `runApprove`.
   - Covered by cards 5 and 11. Complete.
3. **The offer destination rule moves into `OfferLogin`; an own-user machine's user now depends on `SSHDAnswers`, a real loopback dial (card 2).**
   - Set: `peercli#offerDestination` and `runOffer`. Also the dependency's `TestPeerVerbs` row "an own-user machine's offer names the operator's user" (peer-start-root-steps card 11, at `_lym/loom/ahead/peer-start-root-steps/plan/11-offer-destination.md`, line 525 of the dump), and that plan's `TestPeerStart` offer rows.
   - Covered: card 2 edits `TestPeerVerbs` for the WSL row only. It adds no `deps` seam for `sshdAnswers`. The own-user row is not covered.
4. **`runApprove` routes to `approvePending` with no `--offer` (card 11).**
   - Set: every existing `TestPeerVerbs` approve row passes `--offer` (`cli_test.go:185, 207, 226, 252, 364, 483`), so none changes route.
   - Shell guard: the `peer-grant` row (`internal/shellguard/rows.go:824`) and its test table (`rows_integration_test.go:353`), which pins only the `approve … --offer x` form.
   - Docs: `docs/gate-farm.md:152-157, 313-341, 701-707`.
   - Covered: card 11 covers the tests and card 13 the docs. No card lists the shell guard test.
5. **The lacking-package lines name `lym peer start` (card 6).**
   - Set: the targets card 6 lists. A repository-wide `apt-get install` search over every file type, excluding `_lym`, today finds only `machinesetup` files, `machinecli/cli.go:278` and `gatecli/farmssh.go:276` (the Windows script, which the dependency removes). No doc holds the line.
   - Comments that describe the pair line without the literal `apt-get`, such as `gatecli/farmdoc.go:80` ("The line names the packages and the setup script"), are outside card 6's search pattern.
   - Covered by card 6, except `farmdoc.go`.
6. **New frames 25–27, `PeerHello`, `PeerOffer` and `PeerLink` (cards 8 and 10).**
   - Set: `farmwire/messages.go`, `pairing_test.go` (`TestDecodePairing`) and `farmwire/doc.go`.
   - The other files that use frame types use only existing frames, so no exhaustive switch was found.
   - Covered by cards 8 and 10. Complete.
7. **`farmserve.Host` gains `HubFacts` (card 9).**
   - Set: `cmd/lym/farm.go:37` (`farmHost`) and `farmserve/starthost_test.go:32` (`testHost`), which runs every farm mode, `peer-service` included, through `RunMode` in tests.
   - Covered: card 9 covers `farmHost` only. `testHost` builds `Host` with no `HubFacts`, so a `peer-service` mode started through it fails loud under card 9's nil rule.
8. **`AcceptedHub.Packages` in the record and the policy (card 5).**
   - Set: the policy and record readers decode through `records`. No strict decoder (`DisallowUnknownFields`) and no JSON fixture holding hubs was found.
   - Complete.
9. **`join` verb, peer-service test flags and the pending and state files (cards 4, 10 and 12).**
   - Set: `peercli` `newCommand` and `doc.go`; `modes_test.go:24` (mode args only); the lym-files background.
   - Covered by cards 4, 10 and 12. Complete.

## Findings

1. **BLOCKING, consistency.** Location: `_lym/plan/02-offer-public-data.md`.
   - Summary: `OfferLogin`'s new `sshdAnswers` condition changes the own-user offer's destination, which the dependency's `TestPeerVerbs` row asserts. Card 2 gives `peercli` no `sshdAnswers` seam and does not list that row, so the tier0 row turns on whether something answers on the test machine's loopback port 22. It fails where nothing does and passes where something does.
   - Evidence: card 2 lines 46-50 and 65; the ahead plan card 11, line 525 of the dump (`TestPeerVerbs`: "an own-user machine's offer names the operator's user").
   - Missed members: `internal/peercli#deps` and `newHarness` (a `sshdAnswers` seam), and the own-user row of `TestPeerVerbs`.
2. **MEDIUM, consistency.** Location: `_lym/plan/09-peer-service-discovers.md`.
   - Summary: card 9 makes a nil `Host.HubFacts` fail loud for the peer-service mode. `farmserve`'s `testHost`, which runs every farm mode in tests through `RunMode`, builds `Host` with no `HubFacts`, and no card sets the stand-in there.
   - Evidence: `lymnet/farmserve/starthost_test.go:30-40`; card 9 line 31.
   - Missed member: `lymnet/farmserve_test#testHost` (set `HubFacts` to `netkit.StandInHubFacts`).
3. **LOW, consistency.** Location: `_lym/plan/05-approve-from-pending.md`.
   - Summary: cards 2 and 5 remove trust as a prerequisite of offering and approving, and make discovery plus `lym peer approve &lt;machine&gt;` the pairing path. Two way-forwards still name `lym machine release trust` and the token flow as the steps that make a peer, and a test asserts that text. No card lists them.
   - Evidence: `internal/peercli/list.go:28-30`, `internal/gatecli/farmpeer.go:119-123`, `internal/peercli/cli_test.go:333`.
   - Missed members: `internal/peercli#unlinkedWayForward`, `internal/gatecli#peerCause`, and the list row of `TestPeerVerbs`.
4. **LOW, consistency.** Location: `_lym/plan/11-approve-by-pairing-code.md`.
   - Summary: the shell guard's `peer-grant` test table pins only `lym peer approve septim --offer x`. Card 11 makes the no-`--offer` form the main approval, and no card adds a row that keeps it denied to agents.
   - Evidence: `internal/shellguard/rows_integration_test.go:353`; `internal/shellguard/rows.go:824`. I did not read the row's pattern.
   - Missed member: `internal/shellguard` rows test (a `lym peer approve septim` row).
5. **LOW, consistency.** Location: `_lym/plan/06-package-lines-name-peer-start.md`.
   - Summary: card 6 finds its lines only by the literal `apt-get install`. `gatecli/farmdoc.go`'s comments describe the pair line as naming the packages and the setup script without that literal, so card 6's search misses them.
   - Evidence: `internal/gatecli/farmdoc.go:31,80`.
   - Missed member: `internal/gatecli/farmdoc.go`.

## Tool calls

1. Searched for `apt-get install` across all file types, trust-refusal assertions in tests, the `has no offer` message, `farmserve.Host` builders, `FrameRepin` users and gate-farm frame text: these sets were not in the manifest.
2. Read `gatecli/farm_test.go:35-75`, `peercli/cli_test.go:315-340`, the `apt-get` hits, `farmserve/starthost_test.go:20-50` and the docs naming `peer approve`: to confirm the members of those sets.
3. Searched production code and docs for messages naming `release trust`, and `modes_test.go` for mode-flag assertions: readers of the trust prerequisite and of the mode usage.
4. Read `peercli/list.go:20-40` and `gatecli/farmpeer.go:110-128`, and checked for strict policy decoders and JSON fixtures: the way-forward text and policy fixture readers.
5. Listed the `approve` invocations in `cli_test.go` and verb enumerations elsewhere: the routing change's affected tests.
6. Read the peer and setup-script lines of `gatecli/farmdoc.go` and the shell guard's `peer-grant` rows: doc comments and guard coverage outside the cards.

I created no throwaway repository.
