---
round: 1
focus:
  - "internal/sheddriver/tackler_test.go, the new row 'a stop with no log paths still gets its verdict' in TestTacklerCall_SpawnPath: does the shared want-loop, fed four empty strings, check anything about how the prompt renders the missing paths, or only that a verdict came back?"
  - "Every route from a stop to the tackler's judgement with an empty log path (internal/sheddriver: settleFresh, RenderTacklerPrompt, any later read of an open attempt, the hand-on to the arbiter and its prompt): can an empty TraceCopy, StderrPath, TraceDir or DriverLog still keep the stop from being judged?"
  - "contracts/stencils/shed/shed-template-tackler.md, header comment and reading order: is the 'every marker is required non-empty' and 'literal none when absent' wording accurate for each marker it covers, report_path included, and does the body read correctly when a path, such as the trace directory, is 'none'?"
---
Seed focus for round 1, drawn from the decision record and the diff over 5c26b7b6be5ecce28cbfd25fe2319818762a1935..HEAD.
The change is small: four tackler prompt markers gain the `none` fallback, with a stencil comment edit and one new test row.
