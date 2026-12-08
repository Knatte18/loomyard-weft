---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Round 1 fixer-report

All four findings change `internal/discussionparser/append.go`, so they form one group and landed in one commit, `fb3b90d72`.
`lym gate test ./internal/discussionparser ./internal/loomcli` passed: tier0, 2259 passed, 0 failed.

## Changes

- **F1:** `checkMultiLineText` in `append.go` refuses a multi-line decision or rationale that holds a heading line outside a fence.
  It uses `isHeadingLine`, the test the entry-span readers use.
  The error quotes the line: `decision decision holds the heading line "## Foo", so it would split the record's sections`.
  A heading on a later line is refused too, since the span readers truncate the entry there as well.
  The `AppendDecisions` and `insertDecision` doc comments and `doc.go` name the refusal.
  `TestAppendDecision_RefusedFieldWritesNothing` gained the row `DecisionHoldsAHeading`.
- **F2:** the exported sentinel `ErrDecisionTextBreaksRecord` is wrapped by both the fence error and the heading error.
  It is named for what the text does rather than `ErrDecisionTextUnbalanced` as the fix suggested, because a heading line is not unbalanced.
  `internal/loomcli/decision.go` refuses on it before the generic branch, with the new `decisionWayTextBreaksRecord`:
  close the fence, or indent, fence or reword the heading line, then re-run.
  The trailing "; close the fence" is gone from the error text.
  `TestAppendDecision_RefusedFieldWritesNothing` now asserts `errors.Is` on the fence and heading rows.
  `TestDecisionVerb_Refusals` gained the row `decision text that would split the record's sections`.
- **F3:** `entryText` drops only a multi-line text's leading blank lines and trailing whitespace, so its first line keeps its indent.
  A text that ends up on one line is still trimmed whole.
  The empty checks run on its result, so an all-blank text is still refused as empty.
  The `AppendDecisions` doc says how a multi-line text is trimmed.
  `TestAppendDecision_AppendsAtEndOfDecisionsSection` gained the row `multi-line decision opening with an indented code block keeps its indent`.
- **F4:** `checkMultiLineText` returns early for a one-line text, which is written on its label's line.
  The fence check was `fenceLeftOpen`; that function is folded into `checkMultiLineText`.
  The doc comments say the refusals apply to a multi-line text.
  `TestAppendDecision_AppendsAtEndOfDecisionsSection` gained the row `one-line decision and rationale opening with a fence run stay on their labels' lines`.

### Red-check

I committed the change first, broke the code each new assertion covers, and ran `lym gate test ./internal/discussionparser ./internal/loomcli -- -run 'TestAppendDecision_|TestDecision'`.
It reported 9 failures. Each new row or assertion failed against its own break:

- `.../multi-line_decision_opening_with_an_indented_code_block_keeps_its_indent`: with `strings.TrimSpace` back in place of `entryText`, the record was written with `go build` unindented.
- `.../one-line_decision_and_rationale_opening_with_a_fence_run_stay_on_their_labels'_lines`: with the one-line guard removed, the append was refused with the open-fence error.
- `RefusedFieldWritesNothing/DecisionHoldsAHeading`: with the heading loop disabled, the error was nil.
- `RefusedFieldWritesNothing/DecisionOpensAFence` and `/RationaleOpensAFence`: with the fence error formatted with `%v`, the `errors.Is` check failed.
- `TestDecisionVerb_Refusals/decision_text_that_would_split_the_record's_sections`: with the new case disabled, the refusal carried `decisionWayRetry`.

Afterwards I edited every break back, and `git diff` came out empty.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings, none unchecked.
- fix-proposal, LOW, F3 `entryText`: a multi-line text indented four or more spaces on every line is now written as an indented code block, where trimming used to make it a paragraph. **Disputed**, every fix worse:
  - Removing the shared indent would write `"    go build\n    go vet"` as a paragraph again. That is the defect F3 fixed, and the row at `internal/discussionparser/append_test.go:113` would fail.
  - Keeping the first line's indent writes the text as CommonMark reads it.
  - The lens itself says nothing parses the text below the label, so only the rendering changes.

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

None reached this round.
