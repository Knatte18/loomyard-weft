```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: I checked each critical behaviour the diff adds or fixes for a test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. **Rebaseline keeps a begun batch whose cards are not adjacent, and regroups only the cards outside it in plan order.**
   Pinned by the new `TestRebaseline_CardSet` row "a kept batch of cards apart in the plan keeps them, and only the cards between them are regrouped" (`internal/websterengine/rebaseline_test.go`, diff hunk at old line 234).
   The old positional slicing would refuse this plan, so the row fails on a regression.
2. **The id lookup still refuses a kept card that is removed, renumbered, inserted before or reordered.**
   Pinned by the existing rows "a removed card at the last begun card refuses", "a renumbered card refuses", "a card inserted before the last begun card refuses" and "a reordered card at the last begun card refuses".
   The last two were renumbered consecutively; under id lookup each still loses `01-json-flag`, so each still tests the refusal its name states.
3. **The tail is priced after the kept batches and told the start base.**
   Pinned by the existing rows "a tail regrouped by a cost profile is priced after the kept batches" and "the tail is batched told the start base".
4. **The template's `wide` profile builds the dag batchifier and `cautious` the cost one.**
   Pinned by `TestProfileWeights/templateWideDiffersFromCautiousByBudgetAndBatchifier` (`internal/batcher/config_test.go:572-594`).
   The assertion was retargeted, not loosened: it now pins each batchifier by name, and it still pins `max_cards` and the budgets.
5. **Rebaseline refuses a tail card that sits below a kept card in the plan and that the kept card depends on.**
   Pinned by no test.

**Findings**

- **MEDIUM, design, `internal/websterengine/rebaseline_test.go` (`TestRebaseline_CardSet`):** no row covers a dependency between a tail card and a kept card numbered above it, a case this diff makes reachable for the first time.
  - Before the diff, every tail card came after every kept card.
  - Now a kept batch such as {01, 03} leaves a lower-numbered tail card 02 that runs after card 03. If card 02 is edited so that card 03 depends on it, card 02 runs after its dependant, which lands wrong code.
  - The only order row, "a tail that uses a later batch's target refuses with ErrBatchOrder", orders cards inside the tail. No row puts a kept card that uses a lower tail card's target before that tail card.
  - Evidence: `rebaseline_test.go` rows at lines 268–300; the `rebaselineBatches` tail loop and its `CheckBatchOrder` call in `rebaseline.go`.
  - Fix: add one row to `TestRebaseline_CardSet`. Begun batch {01, 03}; card 03 uses a ref that tail card 02 now targets. Expect `ErrBatchOrder`, or the refusal the code settles on.

No narrow test is added that a broad test should hold. The new case is a row in the existing table, and no added test duplicates existing coverage.

Tool calls:
- Read `rebaseline_test.go` 200–232 and grepped the row names in 268–420: my context lacked the full row list and the order-violation rows.

No throwaway repository was created.
