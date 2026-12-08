```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens.

**Per function or branch: the case I ran and the result**

- `labeledParagraph`, text `"x"`: gives `Decision: x`. Correct.
- `labeledParagraph`, text `"a\nb"`: gives `Decision:\n\na\nb`. Correct.
- `labeledParagraph`, CRLF text `"a\r\nb"`: it holds `\n`, so it goes below the label. Correct.
- `fenceLeftOpen`, `"```text\nnever closed"`: the appended blank line is fenced, so it returns true. Correct.
- `fenceLeftOpen`, `"```\nx\n```"`: the fence closes and the appended blank line is not fenced, so it returns false. Correct.
- `fenceLeftOpen`, a closer longer than the opener (`"```\nx\n````"`): it closes, so false. Correct.
- `fenceLeftOpen`, a closer shorter than the opener (`"````\nx\n```"`): it stays open, so true. Correct.
- `fenceLeftOpen`, a closer of the other character (`"Plain.\n~~~\n```"`): it stays open, so true. Correct.
- `fenceLeftOpen`, an inline span on one line (`"```x``` here"`): the info string holds a backtick, so no fence opens and it returns false. Correct.
- `fenceLeftOpen`, a CRLF closer: `fencedLines` strips `\r`, so the fence closes. Correct.
- `fenceLeftOpen`, a fence indented 1 to 3 spaces on line 2+: it opens and closes like an unindented one. Correct. On line 1 the indent is removed by `TrimSpace`, and the same trimmed text is what gets written, so the check and the record agree.
- `fenceLeftOpen`, the one-line text `"```text"` or `"~~~"`: returns true, so the text is refused. Wrong (F2).
- Text balanced on its own, placed in the record: the insertion point lies outside any fence, because `decisionsInsertOffset` finds the heading only outside a fence. After the label and a blank line, fence state starts closed, so the check on the text alone matches the record. Correct.
- `insertDecision`, fence-refusal branch: it runs before the record is written, so the error leaves the record unchanged. Correct.
- `insertDecision`, a record with no Decisions heading and an open fence: `ErrNoDecisionsHeading` is reported first. Acceptable.
- `insertDecision`, a multi-line decision whose first line is `## Foo` or `### …`: it is now written as a real heading, which corrupts the record structure. Wrong (F1).
- `insertDecision`, a multi-line decision whose first line is indented four or more spaces: `TrimSpace` strips that line's indent, so the indented code block does not stay a block. Wrong as against the new doc claim (F3).
- Error propagation through loomcli: the error falls to `case err != nil` and gets `decisionWayRetry` appended (`internal/loomcli/decision.go:1215`). No error is swallowed. Correct.

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/discussionparser/append.go:187-191` (`labeledParagraph`).
  - Summary: a multi-line decision or rationale whose first line is an ATX heading now lands as a real heading. Before this change it sat after `Decision: ` and was no heading.
  - With `## Foo`, `decisionsInsertOffset` (`append.go:467`) ends the Decisions section at that line. The next `decision add` then inserts its entry between this entry's `Decision:` line and `## Foo`, which corrupts the earlier entry.
  - `addedDecisionSpans` (`identity.go:101-103`, `isHeadingLine` at `identity.go:136-138`) cuts the entry span at any heading, `###` included. That truncates the entry for `IdentityText`, `AddedDecisionTexts`, `DroppedCreates` and `CheckAddedEntriesSubset`, so `Drops Create:` and `Withdraws:` lines after the heading are lost.
  - A first line of `### Added after Discussion (x, 2026-01-01): t` creates a phantom entry.
  - `Validate` catches none of this, because an extra H2 is not checked (`validate.go`, `CheckRecordSections`).
  - The same breakage was already reachable from line 2 onward. The diff makes the first line reach it too, while it adds a refusal for the analogous open-fence case.
  - Fix: refuse a decision or rationale that holds an ATX heading line outside a fence, with an error that names it, the same way the open-fence refusal works.
- **F2 — LOW, design.** Location: `internal/discussionparser/append.go:138-142` and `195-199`.
  - Summary: a one-line text that starts with a fence run, such as `"```text"`, `"~~~"` or `"~~~ marks a tilde fence"`, is refused as opening a fence. But a one-line text is written after `Decision: ` on the same line, where it opens no fence. The refusal and its message ("would fence off every later section") are wrong for that input.
  - Fix: apply `fenceLeftOpen` only to multi-line text, or check the line exactly as it will be written.
- **F3 — LOW, design.** Location: `internal/discussionparser/append.go:114` and `183-191`, against the doc claim at `append.go:63` and `doc.go:162`.
  - Summary: `TrimSpace` strips the leading indent of the first line. So a multi-line text that opens with an indented code block (four or more spaces) loses the block on its first line, and only the later lines stay indented. This contradicts "a block on its first line stays a block".
  - Fix: trim only blank lines at the ends of a multi-line text, or narrow the doc claim.

Tool calls: none. Throwaway repositories created: none.
