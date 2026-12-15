```yaml
lens: fix-proposal
outcome: reported
```

Task restated: challenge the reviewer's proposals the fixer applied as proposed (F1–F13), looking for a concrete case where a proposal is wrong or breaks something elsewhere in the artifact.

1. **MEDIUM — F8, `09-sender-peer-routing.md`, `renderFarmStartProgram` naming `<FarmStartScriptPrefix><peer>-<hub>`.** The `-` separator is ambiguous, because peer and hub names are plain base names that may contain hyphens.
   - Peer `a-b` with hub `c` and peer `a` with hub `b-c` both give `a-b-c`.
   - Those two peers' scripts, which carry the pairing token, overwrite each other and share a log again, which is the collision F8 was meant to remove.
   - The overview's `<peer>/<hub>` key is unambiguous because `/` cannot appear in a base name.
   - Use a separator a base name cannot hold, or a nested directory per peer.

2. **LOW — F9, card 9, `runFarmStart` check order.** The card says the empty-SSH refusal "stays only for a hub that sets neither `gate.farm.ssh` nor `gate.farm.peers`", but moving the peer check ahead of it creates a conflict.
   - If `ChoosePeer` bars such a hub as `PeerNoneApproved`, the new first check always fires, and the empty-SSH refusal can never be reached.
   - The text does not say that the peer check is skipped when neither key is set.

3. **LOW — F2, card 9, rig policy cap.** The text says `newFarmRig` writes a policy through `farmkit.PolicyFile` approving the machine name for the origin, but it gives no slot cap.
   - Card 7 says a zero share has no cap, but that is the scheduler's `peerShare{}`, not a policy entry.
   - A `PolicyPeer` with cap 0 could be read as no slots, which would break every rig test.
   - State a cap such as 64, as `ProbeFlags` does.

4. **LOW — F3, card 7, per-peer store walks.** Nothing handles a tree or build store laid out by an earlier build.
   - The RAM root outlives a server restart, and the protocol bump to 15 forces exactly that restart.
   - An earlier build's `trees/<hub>/` and `builds/<hub>/` entries would be read as peer directories, and their object, list and kept-build contents as hubs or builds.
   - Either drop the old layout at start, as is done for pairings, or state why it cannot occur.

5. **LOW — F4, card 7, test placement.** The queue-report assertion was put in "`TestScheduler`'s cap row" through `answerLog.askAs`. That harness drives `scheduler`, not `connection.queueReport`, where the per-peer filtering is done. The row cannot reach the filter unless it builds a `connection`, so name the test that does.

6. **LOW — F5, card 1, `PolicyNone` and the own-user fact.** The own-user fact is "the record's `Mode`", which stays empty until `serve on --own-user` runs. An own-user machine that approves before `serve on --own-user` reports `PolicyNone`.
   - That is probably harmless, because the record is the policy there.
   - For `SetServing(on, ModeOwnUser, …)` itself, the text does not say whether the classification uses the mode passed in or the one already stored.

No other proposal produced a concrete counter-case. F1 holds, since every `ProbeFlags` caller passes `-test-root`. F7, F10, F11, F12 and F13 hold.

Throwaway repositories created: none.

Further tool calls: none, because the context already held everything this lens needed.
