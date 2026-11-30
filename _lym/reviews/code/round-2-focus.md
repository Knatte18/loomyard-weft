---
round: 2
focus:
  - "In internal/boardengine, do tests pin how startOrder (render.go) treats adopt holds: a held task gets no start number, the tasks behind it move up, an adopt-fix hold's own fix task keeps its number, and a render passes the board's holds through to the start order? Check that each such test fails if that behaviour breaks and does not duplicate another test."
  - "Do docs/overview.md and internal/boardengine/doc.go describe the Queue cell as queueCell and startOrder in internal/boardengine/render.go now render it, including every case that leaves the cell empty?"
  - "The board entry asks to fix a bug: does a commit in git log 3f8289d5952d806a9ee121c1243593dcbf18b83f..HEAD carry a Root-Cause: trailer that names the defect the diff removes, rather than a symptom?"
---
