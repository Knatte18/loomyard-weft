```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: checking that the changed text still agrees with the sibling decisions, criteria and cross-references it touches.

**MEDIUM — D15's POST refusal blocks D3's `/hubs` hand-off**
- Changed text: D15's new Bound says "A server in dev mode therefore refuses every POST, so no action and no board write runs". The fix also changed D3: "`lym view open` hands its hub's path with a POST to the server's `/hubs` route carrying the token as its cookie and the server's own Origin".
- Problem: against a dev-mode server, `lym view open --dev <dir>` (which "passes it on") can no longer hand its hub path. A hub reached only through `open` never shows in dev mode.
- D15 needs to exempt `/hubs` from the POST refusal, or D3 needs to hand the path another way. D15 names only actions and board writes as what the refusal stops.

**LOW — the support log's history still sends those items to Open risks**
- Changed text: the decision record's Open risks no longer holds the peer-sent rows or the tenting `n/a` line, and Q10 and Q11 are now resolved.
- Problem: three support-log lines still say those items sit in Open risks:
  - Turn 2 item 8: "The peer-sent gate runs and the tenting `n/a` state go to Open risks for the parent."
  - Turn 3 line 40: "Open risk says F2 writes the same layer."
  - Turn 3 line 59: "board-scope 2 (peer-sent runs, class decision): kept in Open risks for the parent".
- A reader would follow these lines to an Open risks entry that no longer exists. They are history, but nothing marks that round 1 superseded them, for example a review-rounds entry. The "Review rounds" section still reads "_No rounds yet._"

No throwaway repositories created. No further tool calls made.
