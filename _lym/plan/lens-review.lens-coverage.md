```yaml
lens: coverage
outcome: reported
```

Coverage lens: map every decision and acceptance criterion of the decision record to a card and a planned test, and flag gaps.

**Findings**

1. **BLOCKING — Shared Decisions "PATTERN headroom" / card 12.** The plan as written fails `pattern-headroom` and `pattern-card-headroom`.
   - Card 12 fences the `PATTERN-peer-join` line, which is about 330 bytes.
   - `PATTERN.md` is 15,522 bytes and the headroom line is 15,564 (overview "PATTERN headroom").
   - No card shortens other entries, and the overview only says a parent `changes` decision is needed. The decision record holds no such entry.

2. **MEDIUM — D12, the login-user clause, is uncarried.** The record says the login user is "the operator's user on any other, which names none while no sshd answers on that port".
   - Card 2's `OfferLogin` gives the operator in own-user mode and empty in no mode.
   - No card checks whether sshd answers on the recorded port before naming the operator's user, and no test reaches that case.

3. **MEDIUM — D3, "asks it … at each offer exchange and each approval".** Only the exchange asks the reader (card 7 `ownOffer`).
   - Card 10's approval builds its own offer and code with no `HubFacts` call.
   - No card has the peer service ask the reader at an approval, and no test covers it.

4. **MEDIUM — D12 criterion "a pending offer grants no lease".** Card 7's tier1 test checks that the record entry and policy bytes stay unchanged. It then argues that no lease follows, because the farm server admits by the policy alone.
   - No test asks for a lease.
   - The record's criterion names the lease; the plan argues it instead of testing it.

5. **MEDIUM — D12 criterion "with a recorded tailnet status".** Card 7's tier1 meeting test hands in built `tailnet.Status` values with loopback addresses, not a recording.
   - The overview's tailscale decision justifies this, but the record names a recorded status.
   - Either the test runs over the recording, with its addresses mapped through a seam, or the parent records the change.

6. **MEDIUM — D13 criterion "refuses with no terminal", tier1.** Every planned row fakes `d.terminal`.
   - The production `stdioIsTerminal` and `terminalConfirm` (card 10) are reached by no test.
   - This refusal is what keeps an agent's process from approving. The record asks for tier1, where a real `lym peer approve` with no tty would reach it.
   - Overview "test tiers" moves the criterion to tier0 with seams, so the real check goes untested.

7. **MEDIUM — D17 criterion "`lym peer approve --offer <token>` still links two machines … tier1".**
   - The plan points at `TestPeerVerbs`' existing offer-then-approve row (`internal/peercli#TestPeerVerbs`, the "an offer then an approval…" subtest).
   - That row approves in one direction only, at tier0. Neither machine approves the other back, so no link is shown.

8. **MEDIUM — D13 "pins … only on a machine that trusts none" (critical: trust root).**
   - Card 5's rows check the pin on a machine trusting none, and nothing pinned for an offer with no key.
   - No row checks that a machine already trusting a key (its own, or a pin) writes no pin when it approves an offer naming that key.
   - `pinWhenTrustingNone` is the only guard on replacing a hub machine's trust root, per D13's rationale.

9. **MEDIUM — card 5's `PendingKey` refusal (critical: a grant the operator was not shown).** An approval whose shown offer a newer exchange replaced is refused.
   - Neither card 5's rows nor card 10's rows reach this refusal.

10. **LOW — D13 "A hub added later asks for its own approval".**
    - No row covers a pending offer under an approved peer's name with the same key and an added hub.
    - Card 5's row uses another key.

11. **LOW — D12 "again each minute and whenever the read failed".**
    - Card 7 re-reads a failed status only at the next recheck.
    - The record reads as a read on failure, a near operand.

**Other notes**

- Card 7 has the peer service re-exchange every minute and record each offer as pending, approved peers included.
  - Card 5 removes an offer once approved, but the next exchange records it again.
  - So every approved peer keeps a pending offer that counts against the 64 cap.
  - It also sends card 10's no-`--offer` re-approval down the pending path. No card says how an offer that matches the approved entry is treated.
- `peerservice.Hub.Peers` (`gate.farm.peers`, card 6) is read but used by no card. `ownOffer` offers every enabled hub to every peer.
- Card 7's tier1 meeting test dials with production `Dial`, which sets no local address. A loopback dial to 127.0.0.2 may come from 127.0.0.1, which `Admits` refuses. This is row-validity's to confirm.

Tool calls: one read of `loom-fragment-test-economy.md`, the rule the lens told me to read first, which my context lacked.
