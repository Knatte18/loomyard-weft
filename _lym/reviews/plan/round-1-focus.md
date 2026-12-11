---
round: 1
focus:
  - "Cards 6 and 8 (and 7): `loom-resume` and `replay` relaunch kinds. Decide() requires the target record to hold no binding and card 8 replays the held strand through ReplayHeldStrand, which needs reed.json's Held. Read reedengine's hold/relaunch code and settle whether a record-unbound strand is reachable and held for every kind, and whether `loom-resume` then types into the pane the replay bound (resumeParkedDriver, driverresume.go:103)."
  - "Card 2: read EndStrandProcess, RemoveStrand, launchStrandLocked, killReplacedOwnWindowPaneLocked and launchRevivedLocked in reedengine whole. Settle that every claim about which pane id each path kills (and that reed.json's paneId is never read in record-pane mode) holds along the full call chain, and that the planned TestStrandIdentityRecords subtest reaches each branch."
  - "Cards 6 and 7 against the decision record's Decisions D2 to D5, D8 and the acceptance criteria: settle that every Decision step and Constraint (including the Pattern-Departure trailer, D9 note, keep-warm cap constraint, no-tenter refusals) is carried by some card, and that no card adds scope the record does not license."
  - "Card 6: TestDecide size and test economy. Settle whether the one table covers every refusal Decide prescribes, whether each prescribed refusal has a reachable named input after the earlier checks (e.g. orch caller starting in a worktree it parents versus the checks before it), and whether Place rows are reached."
  - "Card 8: the two planned tests. Settle whether the tier assigned to each is right, whether the tier0 test's claim that the target resolves before the tenter check matches the order in runBrokered, and whether the tier1 test's stand-in tenter on PATH is reachable via tenting.Look under test."
  - "Card order and After edges across 1 to 10: settle whether any card uses a symbol created by a later card or by a card not listed under After (cards 7, 8 and 9 against 2, 3, 4, 5 and 6), including the `plan:` glyph names each card uses."
  - "Cards 3, 4, 9 and 10: attack-surface statements. For each new verb, refusal, or removed guard, settle that the Intent states what it lets through and what bounds it; and for card 10 settle that the tenting-gated start of creel's daemon states what bounds it."
  - "Tier0 budget: the overview sums estimates to about 1.6 s. Settle that every card that creates or widens a tier0 test states an estimate (including cards 4, 7 and 9), and that the Verify lines of all cards use the gate form and not a raw test command."
  - "Member glyphs and re-sign arrows on Edit cards (cards 1, 2, 3, 4, 8, 9, 10): settle that Edit targets name member glyphs where the Intent names symbols, and carry the re-sign arrow where the Intent changes parameters, results or receivers."
---

Seed focus for round 1, drawn from reading the overview, the decision record and cards 2, 6 and 8. No item restates a mechanical check or an item on the do-not-flag list.
