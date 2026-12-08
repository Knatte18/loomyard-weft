# Keep a block opening a multi-line added decision a block

`discussionparser.AppendDecisions` wrote each added entry's decision and rationale on the same line as its label, as `Decision: <text>`.
A text whose first line opened a code fence put the opening fence mid-line, where it is no fence.
The closing fence then sat alone on its line and opened a fence that ran to the end of the record.
The record's section check reported every later section missing and said nothing about the fence.

## What changes

- A one-line decision or rationale still follows its label on the same line, so existing entries and their readers see no change.
- A multi-line one starts on the line after `Decision:` or `Rationale:` and a blank line,
  so a fence, list or other block on its first line stays a block.
- A decision or rationale that opens a code fence it never closes is refused before anything is written.
  The error names the field and the open fence, in place of the section-missing findings it used to cause.
  The check reads the text with the same CommonMark fence rule the record's own checks use.

## Design decisions

- Every multi-line text moves below its label, not only one whose first line opens a block:
  one rule covers fences, lists, block quotes and headings alike, with no block grammar to keep in step with markdown.
- The open-fence refusal covers a fence anywhere in the text, not only on its first line,
  since a fence left open anywhere hides every later section of the record.

## Tests

- `TestAppendDecision_AppendsAtEndOfDecisionsSection` gains a row with a decision opening with a fence around a `## Constraints` line and a rationale opening with a list.
  It pins the exact entry written and that the record passes its checks; on the old code the append returned section-missing findings.
- `TestAppendDecision_EmptyFieldWritesNothing` becomes `TestAppendDecision_RefusedFieldWritesNothing`
  and gains rows for a decision and a rationale that leave a fence open, asserting the error and an unchanged record.

## Merge danger

**Door:** two-way
**Blast radius:** discussionparser
