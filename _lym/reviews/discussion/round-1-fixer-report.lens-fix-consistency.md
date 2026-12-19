```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the round-1 change set agrees with the parts of the decision record and support log around it.

**MEDIUM** — in D3's new last sentence and the D3 acceptance criterion, the `--slug` claim contradicts D9's new rationale.
- The changed text reads: each package's tier0 `git_calls` in `lym gate report --slug test-cut-webster`'s `package_costs` "stays 0, as both packages' tier0 rows show today".
- D9's new rationale says the opposite: "with `--slug test-cut-webster` it showed no latest cost yet."
- So today's 0 came from an unscoped read. The slug-scoped report shows no tier0 row yet, and "stays 0" claims a state that report does not show.
- Suggested fix: say the tier0 rows showed 0 without `--slug` today, or say that each tier0 figure read with `--slug` is 0.

**LOW** — D11's rationale ends with "the stale whole-report header is a follow-up note."
- No other part of the record or support log carries that follow-up. The Open risks and Notes for the plan writer sections do not mention it.
- A reader acting on the record cannot see who files the note or when.
- Suggested fix: add it to Notes for the plan writer or Open risks.

**LOW** — D3's rationale says the kept `Geometry`-without-`Git` tests "stay under D2 and D6".
- The two examples it cites, `webstergeom_test.go` and `planbaseline_test.go`, are both in `internal/websterengine`.
- D6 covers only the CLI. The engine's kept pure tests stay under D2 alone.

Everything else the fix changed agrees with its siblings:
- **D4 and D7:** D4's internal tier1 tests either move to a flow or row before deletion, which matches D7's "not deleted until one does".
- **D5, D10 and the D3 criterion:** all three follow D3's new stance on stand-ins.
- **D9 and D11 criteria:** each now names the same reads and evidence as its decision.
- **Support log:** the Round 1 entry notes that it supersedes Turn 3's fixes of interactions 3 and walkthrough 2.

I made no further tool calls and created no throwaway repositories.
