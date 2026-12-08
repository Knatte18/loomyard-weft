```yaml
lens: fix-code-correctness
outcome: reported
```

No findings from the fix-code-correctness lens.

I traced each function and branch the fix added or changed with a concrete input:

- **`entryText`**:
  - `"\n  \n    go build\n    go vet\n"` drops both leading blank lines and keeps the four-space indent.
  - `" foo \n"` comes back as `"foo"`, so a one-line text is trimmed whole.
  - `"   \n\t\n"` comes back empty, so the existing `decision … is empty` error still fires.
  - A CRLF text keeps its `\r` inside the lines, which matches how the readers see the record.
- **`checkMultiLineText`**:
  - The one-line `"```text"` passes, because of the newline guard (F4).
  - `"```text\nnever closed"` is caught: the blank line added after the text counts as fenced, so it returns the fence error wrapping the sentinel.
  - `"## Foo\nmore"` returns the heading error with the quoted line.
  - A heading inside a closed fence (`"```text\n## Constraints\n```"`) is skipped because its line is fenced.
  - `"## Foo\r"` is detected and quoted without its `\r`.
  - `"  ## x"` and `"#tag"` are not headings to `isHeadingLine`, and the readers (`addedDecisionSpans`, `decisionsInsertOffset`) don't treat them as headings either.
- **`decision.go` switch**: the new `errors.Is` case sits before `case err != nil`. The `--from` batch and the amendment rollback both reach it with the same `err`, because the rollback runs before the switch and the switch only refuses.

Callers of the changed behaviour:

- **`committedLacksEntry`** (`decision.go:725`) matches entries by heading through `addedDecisionHeading`. It never compares Decision or Rationale text, so the indent kept by `entryText` doesn't affect it.
- **`recordAheadAlignEntries`** (`aheadwiring.go:109-138`) passes `RealignEntry` texts into the same verb. If one of those texts holds a heading line, it now gets the new refusal, which comes back to the row as refusal text rather than a corrupted record. That is the intended behaviour, not a broken caller.

The new tests fail with the defect in place. The fixer's run with the code broken shows each new row failing:

- the indented-block row
- the one-line fence-run row
- `DecisionHoldsAHeading`
- the two fence rows, failing on their `errors.Is` check
- the loomcli row `decision text that would split the record's sections`

Tool calls:
1. I grepped `decisionByAheadAlign` and read `committedLacksEntry`, to find which callers of the changed append behaviour my context didn't show.
2. I read the `aheadwiring.go:95-140` span, to see how the in-process ahead-align caller builds its decision text.

I created no throwaway repository.
