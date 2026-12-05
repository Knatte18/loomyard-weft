```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced the diff's hunks to the decision record's goal points and its `Added after Discussion` entries.

**Per change:**
- C1, `internal/testkit/tmuxrec/scenarios_test.go:148-150`: the `session-ends` poll now stops only when both `last.Strands` and `last.Listed` read the one strand dead. The change adds a two-line comment above the condition. It traces to D1 and G1.

The diff holds this one hunk and nothing else (`001-internal-testkit-tmuxrec.diff:5-15`), so no change is untraced.

**Per decision:**
- G1, the board entry's Idea (`decision-record.md:10`), "Find what the case races with and make it hold, or say why it cannot": built by C1. The race is that the listing read comes before the status read, as `reading` shows at `scenarios_test.go:32-38`. The commit message and its `Root-Cause:` trailer name it, and C1 makes the poll hold.
- D1, `Added after Discussion (parent): No test seam: the race lives in the test scenario's own poll` (`decision-record.md:17-21`): built by C1. The fix changes only `scenarios_test.go`, and the poll stops only once the listing and reed's status both read the strand dead (`scenarios_test.go:150`). No red-first test was added, as D1 asks.

The `## Seen` paragraph (`decision-record.md:4-6`) reports the failure and asks for no change, so it is not a decision to build.

**Findings:** none.

**Tool calls:** none. My context already held the diff, the decision record, the scenario file and the commit log.

**Throwaway repositories:** none created.
