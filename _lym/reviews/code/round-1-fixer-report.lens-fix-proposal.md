```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I tested each proposal the fixer carried out (F1–F4) against concrete inputs.

- **F1, refusing a heading line in a multi-line text:** no finding. A heading on a later line was already accepted before this change, and every structural reader ends an entry there (`addedDecisionSpans` uses `isHeadingLine`), so refusing it stops silent truncation. The other forms all behave the same way the record's readers do:
  - an indented `   ## x`, a quoted `> ## x` and a heading inside a fence are not refused, and no reader takes them as headings either;
  - a setext heading is neither refused nor read as a heading.

  The one in-process caller, the ahead-align call at `internal/loomcli/aheadwiring.go:128`, now gets a refusal where it used to corrupt the record. That call already reports any refusal back to its row, so nothing breaks.
- **F2, the sentinel and its way forward:** no finding. With `--amends-plan` set, `rollBackAppend` runs before the switch. That order existed before this change and applies to every append error, so it is not new.
- **F3, keeping the first line's indent:**
  - LOW. Changed text: `entryText` at `internal/discussionparser/append.go`.
  - Summary: a multi-line text indented four or more spaces throughout, such as one pasted from an indented heredoc, `"    Keep the cache per run.\n    Because it races.\n"`, used to be written as a prose paragraph. It is now written as an indented code block.
  - Evidence: before the fix, `strings.TrimSpace` took the indent off the first line only, so markdown read the later lines as continuation lines of that paragraph. `entryText` now keeps the first line's indent, which turns the whole text into a code block.
  - Impact: this is a rendering difference only, since no reader parses the text after the label. The fix keeps a deliberate indented code block as a code block, and the price is that prose indented by accident becomes one too.
- **F4, checking a one-line text for a fence:** no finding. `labeledParagraph` and `checkMultiLineText` both look at the same `entryText` result to decide whether a text spans more than one line. A text that uses `\r` alone as its line break counts as one line in the writer and in every reader, since all of them split on `\n`.

I created no throwaway repository.

Calls made:
1. Grepped `internal/loomcli` for `decisionByAheadAlign` and for other places that build a `Decision:` field, to find in-process callers that F1's wider refusal could reach. My context did not show them.
2. Read `internal/loomcli/aheadwiring.go:95-150` to see how the ahead-align call handles a refusal. My context did not show it.
3. Read the `RealignEntry` struct in `internal/loomshed/dependencyawait.go` to see where the ahead-align decision text comes from. My context did not show it.
