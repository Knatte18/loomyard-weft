```yaml
lens: fix-affected-set
outcome: reported
```

Task: the affected-set check of the fix for this round's set-type findings.

Findings left unchecked: none of the set-type ones (F1, F3, F4, F14, F15, F16, F18).

No findings.
- **F1:** the policy readers the card now lists cover every non-test reader of `PolicyFile` that an own-user server reaches. The two readers in `entry.go` serve only a farm user. The one test call, `pruneRevokedPeers` in `ramroot_test.go`, keeps its signature.
- **F3:** every `Peer.Slots` literal and read found sits in a member that card 3 lists, or in a test it deletes or renames.
- **F14:** the peer-approval text left outside the searched directories is in `boardengine`, which card 7 lists, and in `PATTERN.md`, which the later cards rewrite. The `slackengine` hits are Slack approvals.
- **F15:** the current mentions of `lym peer serve` and `revoke` fall to cards 5 and 6. The `offer` and `approve` mentions fall under card 7's targets or its text-search rule.

Outside the fix's scope: `ReadOffer` (`lymnet/peerengine/offer.go`) and `tokenFlowSentence` (`internal/peercli/join.go:21`) name removed verbs, and card 7 lists neither by glyph.

Extra tool calls:
1. An `awk` over the sources naming the removed verbs, because my context had the hit lines but not their enclosing declarations.
2. A `grep` for test calls of the re-signed policy readers and for `.Slots` reads, because my context had only the literal searches.
3. A `grep` for peer-approval text outside the searched directories, because my context had no such search (the output was too large to use).
4. The same search, narrowed, plus the enclosing functions of the `cli_test.go` and `approve.go` slot reads.
