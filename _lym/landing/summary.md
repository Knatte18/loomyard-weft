# Write a multi-line added decision below its label; refuse a broken one

`discussionparser.AppendDecisions` wrote each added entry's decision and rationale on its label's line, as `Decision: <text>`.
A text whose first line opened a code fence put that fence mid-line, where it is no fence.
The closing fence then sat alone on its line and opened a fence that ran to the end of the record.
The record's section check reported every later section missing and said nothing about the fence.

Closes #415

## What changes

- A one-line decision or rationale still follows its label on the same line, so existing entries and their readers see no change.
  A one-line text that starts with a fence run, such as ```` ```text ````, is accepted, since on the label's line it opens no fence.
- A multi-line one starts on the line after `Decision:` or `Rationale:` and a blank line,
  so a fence, list or indented code block on its first line stays a block.
  `entryText` drops only its leading blank lines and trailing whitespace, so its first line keeps its indent.
- A multi-line decision or rationale is refused before anything is written when it leaves a code fence open,
  or when it holds a heading line outside a fence.
  Both errors wrap the new sentinel `discussionparser.ErrDecisionTextBreaksRecord`;
  the fence error names the field, and the heading error also quotes the heading line.
- `lym loom decision add` refuses on that sentinel with its own way forward:
  close the fence, or indent, fence or reword the heading line, then re-run.
  The generic way forward said only to re-run, which refuses the same text again.

## Design decisions

- Every multi-line text moves below its label, not only one whose first line opens a block:
  one rule covers every block construct, with no block grammar to keep in step with markdown.
- The heading refusal covers a heading on any line of the text, not only the first.
  The readers of added entries end an entry at any heading line,
  so a heading inside the text would truncate the entry and lose its `Drops Create:` or `Withdraws:` lines.
  A heading line of the form `### Added after Discussion (…)` would also make a phantom entry.
- `checkMultiLineText` uses `fencedLines` and `isHeadingLine`, the same fence and heading tests the record's readers use,
  so a text it passes reads the same way to them.

## To check by hand

- `isHeadingLine` counts only a line that starts with one to six `#` and a space.
  A text holding a heading indented by one to three spaces, or a bare `#` line, passes the refusal;
  check that the entry-span readers, which use the same test, also do not end an entry there.

## Merge danger

**Door:** two-way
**Blast radius:** discussionparser

The blast radius takes one word, so it names the module that writes the record.
The change also reaches `internal/loomcli`, where `lym loom decision add` gains the refusal on `ErrDecisionTextBreaksRecord`;
a mistake there costs a wrong refusal message, not a damaged record.
