```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed (lens fix-proposal).

**MEDIUM: F10, card 5 removed, and the new paragraph in `06-drift-cut.md` step 2.**
- The new text says of the four producer tests that "each already drives its producer over the rig's fixtures, so no card rewrites them". This comes from the reviewer's premise that all four are already tables over card 2's fixtures.
- `TestJudgementGate` (`internal/driftengine/judge_test.go:16-60`) uses no fixture. It builds `Deps{Paths: NewPaths(t.TempDir())}` itself, then writes the judge request and the judgement file with `os.WriteFile`.
- `TestDriftExpect` is a set of `t.Run` groups, not one table.
- D4 in the decision record says "each producer's existing test (baseline, await, expect, judge) becomes its flow over the rig".
- With card 5 gone, no card makes the judge test a flow over the rig, and card 6 states a fact the code disproves. A card (or a line in card 2 or 6) is needed to put `TestJudgementGate` over the rig, or the sentence must say what the judge test does today.

No other proposal carried out as proposed (F1, F2, F3, F4, F5, F6, F7, F9, F11, F12) broke in a case I could build.

Outside my lens: in the overview's line-budget table, the `cmd/lym` row's cells ("915 removed, …", "its own fold") do not fit the column headings "Net lines the earlier cards add" and "Lines the cut card removes, at least".

Tool calls: none. No throwaway repository was created.
