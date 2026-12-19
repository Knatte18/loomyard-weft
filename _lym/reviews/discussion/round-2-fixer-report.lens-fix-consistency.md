```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the round-2 change set agrees with the sibling text it touches.

**LOW: the question ledger's Q4 still says the single-case flows fold into families**
- Changed text: D4's `internal/loomcli`, `tier1` bullet. `brokerrun`, `resumerefusal` and `TestLoomVerbsOverABadReedPair` now stay as their own flows.
- Its unchanged twin: `support-log.md` Question ledger Q4 still reads "`loomcli` single-case flows into families with the builder cap lowered".
- Q2 and Q5 got a follow-up line when round 1 changed their picks. Q4 got none for this change.

**LOW: D2's pre-bootstrap verdict still says that flow's assertions "fold"**
- Changed text: D4 now keeps `TestLoomVerbsOverABadReedPair` as its own flow and adds two steps to it.
- Its sibling: D2's refusal-kind candidate still says "the pre-bootstrap flow's assertions of it fold".
- Before the fix, "fold" matched D4's rule that every single-case flow folds into a family. That flow no longer folds, so a reader can't tell whether its refusal-kind assertions go into `step_test.go`'s table or stay in the flow.

Everything else agrees:
- D2's notice-stamp bullet matches D4's `notifystamp` fold and D5's narrowed lower-package line.
- The D2 burlerengine order matches D4's engine-flow clause and D5's shuttle-classification line.
- D6's body matches its tool-facts pin and the `Review: D6` criterion.
- The support log's Turn 4 `--slug` line was rewritten to match D6.
- The D2 criteria no longer ask for every branch.
- D1's wording matches D4.

No further tool calls; no throwaway repositories created.
