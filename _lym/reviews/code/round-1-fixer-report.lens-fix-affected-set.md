```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the fix covers every member of each set-premised finding.

Unchecked findings: none. F1's snapshot-read error stops, F2's plan-check call sites under `internal/loomshed`, F5/F6, F7's production `PlanTable` snapshot site and F8's static-prose assertions are each covered.

Findings:

1. **MEDIUM**: `internal/loomcli/wiring_test.go:647-694`, the new `TestWire_PlanTableNamesTheAheadSnapshots`. The test was inserted between `TestWire_DiscussionTableEvaluatesToExpectedShape`'s doc comment and its `func` line.
   - Lines 647-652 ("TestWire_DiscussionTableEvaluatesToExpectedShape evaluates c.env.DiscussionTable()…") now document the new Plan-table test at line 653.
   - The Discussion test at line 694 has no comment.
   - The new test has no doc comment of its own.
   - Fix: move the new function above line 647 or below the Discussion test, and give it its own comment. It is committed in the F7 commit, so the fix needs its own commit.

Tool calls:
1. Grep for `ValidateFormat(`, `ValidateDispatch(`, `JoinParts(` and `.Ahead`: the context lacked the full set of plan-check call sites for F2.
2. `git diff` of `markers_test.go` and `discussion_test.go`, plus a grep for exemption mentions: the context lacked those test hunks (F8) and the repository-wide mentions (F1, F2).
3. Grep around the two wiring test functions: the context did not show the lines above the insertion point after the edit.
