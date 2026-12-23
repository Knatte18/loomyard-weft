```yaml
lens: coverage
outcome: reported
```

Task: coverage lens over the plan. These are defects only.

**1. BLOCKING: D8 and the criterion "a blocked machine's next call is refused and names the block" (cards 5 and 6)**
- When the blocked sender was the last one `--farm-for` named, the lease refusal does not name the block.
- Card 5 makes `policyOf` write `serving_off` true unless `Record.Farms`. It keeps "the farm half is off" as the first refusal in `Admit`.
- Card 6 drops the farm half when the last farmed machine is blocked, but places `AdmitPeerBlocked` only "before `AdmitPeerUncovered`". `AdmitServingOff` therefore answers first and names `lym peer join --farm-for <sender>`.
- The planned `TestAdmit` row, "a blocked peer", passes without catching this, because it does not set `ServingOff` as well.
- Evidence: `lymnet/farmcore/peers.go:208-209` (`ServingOff` is the first case); `lymnet/farmcore/peers_test.go:126` (`ServingOffRefusesFirst`).
- Fix: check the block before the farm half, and give the row both facts.

**2. MEDIUM: D11, D1 and D4 on WSL (cards 8 and 10)**
- No card makes the join's first round read the Windows feed.
- Card 8's `AskRound` "reads the tailnet status once". Card 10 says only that `runPeerServiceMode` makes `Status` read the feed.
- The Intent never says that the `askRound` seam in `productionDeps` does the same. `tailnet.Read` returns `ErrNoTailscale` in such a distribution, so the round finds no one. No release key is pinned, and `--farm-for <found name>` is refused.
- D4 has the feed arrive "and then the join".
- The planned WSL rows of `TestPeerJoin` run over the fake seam and cannot show the gap.
- Fix: state the wiring in card 10, best through one shared builder of the status reader.

**3. MEDIUM: D4's key cap (cards 7 and 10)**
- D4 evicts "the oldest key that no connection has proved". Card 7 unmarks a key only when "recording a peer".
- A WSL distribution with `HiddenSource` proves its key to a caller it answers as unlearned. That key stays marked and can be evicted.
- The caller has already recorded the key as proven. After an eviction the distribution comes back with a new key under a known name, which rule 3 of `LearnPeer` refuses until someone runs `lym peer forget`.
- The planned key-cap rows keep "the same literals", so they do not cover a key that was proved but not recorded.
- Evidence: `lymnet/peerengine#dropMarkedPastCap` and `lymnet/peerengine#unmarkKey`, where `Approve` is the caller today.
- Fix: unmark the key once a connection has proved it, and add a row to `TestLearningAPeerFollowsItsProvenKey`.

**4. MEDIUM: D8 and D1, ending an open link (cards 6 and 7)**
- No planned test asserts that an open link ends after a block, forget or leave, or that the open link carries the block notice first.
- The existing subtest covers the end of a link after a revoke. Card 7 says the other subtests "become rows of" a list, and that list only has a blocked machine coming back.
- A link that stays open keeps carrying mail and releases for a machine the operator shut out.
- Evidence: `lymnet/peerservice/meeting_integration_test.go:493` and `:587` (`LinksOnlyMachinesThatApproveEachOther` revokes while linked).
- Fix: extend the blocked row of `TestJoinedMachinesLinkAndNoOtherDoes`. Block while linked, then assert that the link ends and the other side holds `BlockedBy`.

**5. MEDIUM: D3, "What D1's flags bound to the replaced key then drops, and `lym peer list` says so" (cards 7 and 12)**
- Rule 3 of `LearnPeer` drops the flags and "the verdict says so".
- No card stores that verdict where the list can read it, or has `lym peer list` print it. Card 7's list text covers only a name held under another key and the machines turned away at 64. Card 12 does not mention it.
- A farm could silently lose a `--farm-for` binding this way.
- Fix: keep the drop in `Meeting.Cause` and name `lym peer join --farm-for <machine>` as the way forward.

**6. LOW: criterion "a third machine on the tailnet joins, and both list it within two minutes with no step on them"**
- The overview's "Real machines" decision defers this criterion to the operator after the release.
- The meeting test runs two services only, so no test shows an already linked pair learning a third. `loop.dialRound` skips linked addresses, so the mixed case is a path of its own.
- Fix: add a third service to one row of the meeting test and fire one recheck. The timing follows from `statusRecheck`, which is one minute.

**7. LOW: fate of a meeting subtest (card 7)**
- `EndsAnExchangeWhoseOfferNamesAnotherMachineThanTheHello` is neither kept nor dropped by name. The check it holds, in `readPeerOffer`, stays.
- Evidence: `lymnet/peerservice/meeting_integration_test.go:662`.
- Fix: say that it stays as a row, with the word naming another machine than the proved hello.

**8. LOW: card order in card 4**
- Card 4 says that in a first join "Blocks … stay", but `Record.Blocked` does not exist until card 6.
- D8's rule that blocks survive a leave and the next join has no row either. Card 6's leave row asserts the join, the units and the key lines only.
- Fix: move the sentence to card 6 and assert the kept block in the leave row.

**Decisions with a card and a test, apart from the findings above**

| Decision | Cards | Tests |
|---|---|---|
| D1 | 4, 6, 8 | `TestPeerJoin`, `TestPeerVerbs` |
| D2 | 5, 7 | `TestAdmit`, `TestChoosePeer`, `TestStart_StartsTheFarmServerOnlyWhileItServesAPeerAsThisUser` |
| D3 | 1, 2, 7 | `TestLearningAPeerFollowsItsProvenKey`, the meeting test |
| D4 | 10 | the meeting test, the root-step and start tests |
| D5 | 9 | `TestPeerJoin`, `TestPeerVerbs`, the meeting test |
| D8 | 6, 7 | `TestPeerVerbs`, `TestAdmit`, the meeting test |
| D9 | 3 | the renamed pool test, `TestRAMRootSizing`, `TestScheduler` |
| D10 | 11 | `TestStore_MachineInbound` |
| D11 | 8, 9 | `TestPeerJoin`, the meeting test |
| D14 | 4 to 7, 12 | `TestPeerVerbs` |
| D15 | 4, 5, 12 | `TestPeerJoin`, `TestChoosePeer`, `TestPeerVerbs` |
| D16 | 7 | review only |

**Further tool calls: 1**
- One shell search read the subtest names and the `Revoke` call in `meeting_integration_test.go`, the readers of `ServingOff` and `PeerService`, `UnitStarts.ownUserServes`, and the `TestAdmit` rows. My context held only the names of these tests, not their rows, and no list of those readers.
