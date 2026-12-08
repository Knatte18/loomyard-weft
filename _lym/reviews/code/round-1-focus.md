---
round: 1
focus:
  - "Readers of added entries: internal/discussionparser (carryover.go, partsplice.go, replacecheck.go, identity.go) and internal/loomshed/darnwrite.go read `Added after Discussion` entries back from the record. Does any of them expect the text on the same line as `Decision: ` or `Rationale: `? If so, does a multi-line entry written as `Decision:` plus a blank line plus the text still parse, fold through `decision replace`, and render the same way?"
  - "Merge danger: the summary calls the door `two-way` with blast radius `discussionparser`. Does the new multi-line layout change a record format that another binary or a later run reads, such as darn, drift, a Sketch fold, or an older lym reading a newer record? If it does, are the door and the blast radius wrong?"
  - "fenceLeftOpen in internal/discussionparser/append.go: settle whether reusing fencedLines on the trimmed text with a trailing blank line gives the right answer for CRLF text, a closing fence that is longer than the opener or uses the other character, an inline triple-backtick span on one line, and a fence indented 1 to 3 spaces. Also settle whether a text that is balanced on its own can still leave the record fenced once it is placed below its label."
  - "labeledParagraph: once the text moves below its label, does a multi-line text whose first line is indented four or more spaces, or is a setext underline or a heading, change the record's section structure or the section check? A `## ` heading line outside a fence in a multi-line decision is the case to check against the record's validators."
  - "Tests: does the new row in TestAppendDecision_AppendsAtEndOfDecisionsSection, and the reshaped TestAppendDecision_RefusedFieldWritesNothing with its error-prefix assertions, follow the rubric's test-economy rules? Does the change from map to table keep every earlier row's coverage?"
---

The diff touches only `internal/discussionparser`.
The main risk is outside it: code that reads added entries back from the record, and whether the summary's merge-danger call covers those readers.
