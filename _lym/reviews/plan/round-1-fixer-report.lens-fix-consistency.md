```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fixer's change set with the fix-consistency lens, looking for siblings, cards, rows or cross-references that now disagree with the changed text.

**1. MEDIUM — card 11, the declared-list sentence**
- **Changed text:** "its wait runs from 1 s doubling to 30 s while no candidate answers, at least 1 s separates the starts of two dials, and it spawns nothing."
- **Summary:** This contradicts the same card's pass rule and card 13's acceptance test.
- **Evidence:** Card 11 says "a pass dials each candidate in turn", and nothing makes those dials wait 1 s apart. Card 13's tier1 test depends on the server dialling the next candidate right after a closed port refuses. The new redial rule at card 11 line 35 sets the floor only for "a redial after a lost connection". The sentence should bound the starts of two redials or passes, not of any two dials.

**2. LOW — card 11, the backoff-reset row in `TestRun`**
- **Changed text:** "a later pass that completes the handshake resets the backoff, so a pass after its loss that connects to nothing waits 1 s again"
- **Summary:** This row now leaves its expected waits open.
- **Evidence:** With the new floor, the loss is followed first by a floor wait through the same recording `After`. Only the new close-at-once row injects a `Now` that does not advance. Unless this row also injects `Now`, the recorded sequence holds a clock-dependent floor wait before the 1 s backoff, and "waits 1 s again" does not say which recorded wait it asserts. Under `Options`' rule ("a nil ... now means production's"), this row runs on the real clock.

**3. LOW — card 12's Edit list against the decision record's new entry**
- **Changed text:** "`internal/testkit/doc.go`'s exempt-kit sentence and `TestEnforcement_TestkitInvariant` already admit `lymbin`'s `os/exec` import ... so neither changes."
- **Summary:** The plan now differs from the recorded decision.
- **Evidence:** The entry "Added after Discussion (parent, 2026-11-30)" in `_lym/discussion/decision-record.md` says "Card 12 ... adds under Edit: internal/testkit#TestEnforcement_TestkitInvariant ..., internal/testkit/doc.go ... and pattern/PATTERN-test-isolation.md". Card 12 lists only the last of these (plus `PATTERN.md`). The reason not to edit them holds: `enforcement_test.go:63` and `doc.go:9` already admit lymbin. Still, until the parent amends the record, a reader comparing card 12 with the decision record sees two Edit targets missing.

No other twin was left stale:
- `farmkit` is gone from every card and from the overview's scope decision.
- `ProtocolVersion` stays only where `Hello` is meant (card 11 line 34, card 8).
- The redial wording now agrees between the overview's Shared Decision and card 13 line 54.
- Card 15's and card 16's outside-hub refusals match.

Tool calls made: none. My context already held every changed file and its siblings.
