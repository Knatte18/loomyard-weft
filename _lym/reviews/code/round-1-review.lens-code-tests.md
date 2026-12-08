```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or fixes that is critical, find the test that would catch its break, and flag any narrow test that a broad test could hold.

**Per critical behaviour, the test that pins it:**
- **A multi-line decision or rationale goes below its label, so a fence or list on its first line stays a block and later sections stay visible.** This fixes the record corruption, where a fence ran to the end of the file. It is pinned by the new row of `TestAppendDecision_AppendsAtEndOfDecisionsSection` (`internal/discussionparser/append_test.go:89-94`). The row asserts the exact bytes written. It also asserts that `AppendDecision` returns no findings with a fenced `## Constraints` line in the text, so the real `## Constraints` section is still found. On the base code, `Validate` would return findings and the `t.Fatalf` at `append_test.go:107` would fire.
- **A one-line text stays on the same line as its label, so existing entries and their readers see no change.** It is pinned by the rows of the same test that expect `wantEntry` (`append_test.go:30-31`), built from the one-line `addedDecision()` at `append_test.go:19-27`.
- **A decision or rationale that leaves a fence open is refused, and the record is left unchanged.** It is pinned by the rows `DecisionOpensAFence` and `RationaleOpensAFence` of `TestAppendDecision_RefusedFieldWritesNothing` (`append_test.go:136-137`). They assert the error prefix and the unchanged record (`append_test.go:149-153`). The `RationaleOpensAFence` row also covers a closer of the other character: a backtick run does not close a `~~~` fence.
- **The empty-field refusals.** These are existing behaviour, carried over row for row from the old map into the table at `append_test.go:132-135`. The new error-prefix assertion tightens them and loosens nothing.

**Narrow tests a broad test could hold:** none. The diff adds one row to the existing broad append test and two rows to the existing refusal test, and adds no new top-level test. Switching the refusal test from a map to a table keeps all four earlier cases.

**Findings:** none.

Tool calls:
1. `grep` on `internal/discussionparser/*_test.go` for `addedDecision`, `allSectionsContent`, `wantEntry` and the existing `Decision: ` rows. My context held only the diff hunks, not the fixtures that show the one-line layout is pinned.

I created no throwaway repositories.
