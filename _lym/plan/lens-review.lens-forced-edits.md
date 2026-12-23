```yaml
lens: forced-edits
outcome: reported
```

Task: forced-edits lens over the 12-card plan. Every existing glyph the cards list resolves, 330 in all. Findings only.

**BLOCKING**

1. **Card 7, deleted peerengine test helpers: one caller is unlisted.**
   - `lymnet/peerengine_test#TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot` calls one or more of `offerToken`, `approveFarmPeer`, `recordPending`, `wantPin`, `offeredKey`.
   - Card 7 deletes four of those and changes the fifth, `offeredKey`. Only card 10 lists the test, so the tests of `lymnet/peerengine` fail to build at card 7.
   - Evidence: a caller search in `lymnet/peerengine/peerengine_test.go` puts such a call inside this test.
   - Fix: add the member to card 7's Edit list, linking its peer the new way.

2. **Card 3, removal of `Peer.Slots`: one literal is unlisted.**
   - `lymnet/farmserve/ownuser_integration_linux_test.go:108`, in `lymnet/farmserve#TestOwnUserServerConfinesAPeersRun`, builds a `peerengine.Peer` (it sets `Mode`) and its line sets `Slots:`.
   - Card 3 does not list the test; card 5 does. The tier1 build fails at card 3.
   - Fix: list it on card 3.

3. **Cards 2 and 3, seam structs without their test.**
   - `lymnet/farmwire/pairing_test.go` marks `PeerHello`, `Hello` and `Handoff` with `//lym:seam` (`Hello` at :39, `Handoff` at :45), and its table lists JSON member names (:207 lists `approves`).
   - Card 2 adds four members to `PeerHello`, and card 3 edits `Hello` and `Handoff`. Neither lists `lymnet/farmwire_test#TestDecodePairing`; only card 7 does.
   - This trips `seam-test-unlisted` on both cards. On card 2 the member list for `PeerHello` also goes stale.
   - Card 2's new wire structs `PeerKey`, `PeerProof` and `PeerVerdict` also need their `//lym:seam` lines and rows there, and no card says so.
   - Fix: list the test on both cards and name the registrations in card 2's Intent.

4. **Card 10, `RootSteps.Farm`: a caller that wants the full script is unlisted.**
   - `lymnet/peerengine/setup_integration_test.go:36-37`, in `TestTheRootStepsShellScriptsParseAndTheFarmWindowOutlivesAFailingWatch`, builds `RootSteps{… WSL: true, FarmUser: true …}` with keyed fields.
   - With `Farm` left false it gets the feed form, which has no farm window, and the farm window is what the test exercises.
   - Fix: list the test on card 10 and set `Farm`, or state that `FarmUser` implies the full form.

**MEDIUM**

5. **Card 7, helpers left without a caller.**
   - `internal/peercli#farmDestination`, `#portWithoutScheme` and `#recordedPort` appear to serve only the offer and approve paths that card 7 deletes. The only referencing members I found are in `approve.go`, `cli.go` and `verbs.go`. `#quoted` needs the same check.
   - `lymnet/peerengine#ensureUnmarkedKey` appears to serve only the deleted `MakeOffer` (the hand-out case at `pending_test.go:186`). I did not open that call.
   - The tier1 reachability scan in `cmd/lym` refuses such functions, and the overview's "Reachability" decision says they go in the same card.
   - The `approve.go` constants `noReleaseTravelsNote`, `hubsWayForward`, `slotsPrompt` and `hubChoicePrompt` go stale too, as do the `deps` seams only an offer read.
   - Fix: add them under Delete after confirming each has no other caller.

6. **Card 9, the wait-guard list is not updated.**
   - `cmd/lym/daemonwakeups_test.go` names the files that hold an unbounded wait or its loop, `lymnet/peerservice/discovery.go` and `link.go` among them.
   - Card 9 puts an accept loop (`loop.acceptSocket`) and a standing ssh session in the new `lymnet/peerservice/sshlink.go`, and registers neither. The test may still pass, but the new file then goes unchecked for sub-second waits.
   - Fix: add `cmd/lym#unboundedWaitFiles` to card 9.

7. **Card 3, its repository-wide rewording misses hits of its own search.** The missed "approved caps", "sum of the caps" or approval-sized-pool texts are:
   - `lymnet/farmwire/pairing.go:46`
   - `lymnet/farmwire/runmessages.go:300`
   - `internal/gateslot/config.go:90` (`#Config`)
   - `internal/gatecli/farmdoc.go:91` (listed only on card 7)

8. **Card 7, its repository-wide "approved" rewording misses members its own search finds.**
   - `lymnet/farmserve#pruneRevokedPeers` (`prune.go:44,47`, a logged text) and the header of `prune.go`
   - `lymnet/farmserve#Options`, `#Run` and `#serveStored` (`serve.go:121,163,174,366`), and `dial.go:273`
   - `lymnet/farmserve/modesownuser.go:134`, `scheduler.go:159`, and `connection.go:543,620`
   - `lymnet/farmcore#BarNoPeer` (`placement.go:14`), and the field `AdmitFacts.PeerApproved` with its uses in `TestAdmit` and `connection.admit`
   - `internal/gatecli#choosePeerFarm` (`farmpeer.go:50,55`)
   - `lymnet/testkit/farmkit/farmkit.go:272` and `probes.go:80-109`
   - The record's review criterion says no message or doc calls a machine approved, and the card claims "every remaining hit".

**LOW**

9. **Card 7 keeps a test name with the retired term.** `internal/peercli#TestPeerLinkRefusesAllButAnApprovedPeersHub` is edited on cards 5, 7 and 9 but never renamed, and `pattern/PATTERN-gate-farm.md:52` cites it. A Rename pair on card 7, which already edits that file, would settle it.

10. **Card 5, a stale fixture.** `lymnet/farmlisten/state_test.go:52-54` uses a refusal text naming `lym peer serve on`, a verb card 5 removes. The test stays green, but the example names a verb that no longer exists.

11. **Card 6 relies on earlier results without declaring them.** It calls `UserUnits.Disable` (card 5) and clears `Joined`, `Send` and `FarmAll` (card 4), but has neither an `After` nor a `Uses` entry for them.

**Sets checked**

| Change | Cards covering it | Gap |
|---|---|---|
| Node id | 1 | none found |
| Peer wire messages | 2, 7 | finding 3 |
| Scheduler share and `admit` callers | 3 | none found |
| `Peer.Slots` users | 3 | findings 2, 7; hits under `internal/` partly unseen, since my output was capped |
| `SetServing`, `ServingOff`, `RecordPeerServiceStarted` | 5 | finding 10 |
| `Revoke` callers | 6 | none found |
| Offer and approval callers | 7 | findings 1, 5, 8 |
| `Meeting.Approves` users | 7 | none found |
| `Discovery.WSL` users | 10 | none found |
| `RootSteps` and setup record | 8, 10 | finding 4 |
| `MachineMail.Deliver` callers | 11 | none found |
| Guard row and golden settings | 4, 5, 6, 7, 9 | none found |

**Tool calls**

1. `lym quarry resolve` on every listed glyph: no resolution of the card targets was in context.
2. Search for users of the changed scheduler, serving, admission, `Approves` and offer members: context held a text inventory, not every hit.
3. Search for users of `WSL`, `RootSteps`, setup records, mail delivery, slots and the peercli helpers: same reason.
4. Search for test names in docs, seam markers and guard-list entries: context held only descriptions of those lists.
5. Read the saved output of call 3 and the full seam list: call 3 was cut to a preview.
6. Listed the enclosing member of each caller: context lacked which tests and functions hold the calls.
