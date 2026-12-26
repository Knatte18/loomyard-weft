---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/sheddriver/tackler_test.go:492
    summary: "The row with no log paths checks nothing about how the four missing paths render: its wants are empty strings, which every prompt contains, and the report row's `none` want is met by the stencil's own rule line"
    fix: "In TestTacklerCall_SpawnPath, replace the wantReport block (lines 488-491) and the path wants of the loop at line 492. Loop over f.reportPath, f.traceDir, f.driverLog, f.traceCopy and f.stderrPath: count the empty ones, and for each non-empty one keep the check that spec.Prompt contains it. Then assert that strings.Count(spec.Prompt, \"`none`\") equals that count plus one, the one being the line \"A path reading `none` is absent.\" in the body of contracts/stencils/shed/shed-template-tackler.md; say so in a short comment. Keep the other wants of the loop as they are, and add no new row or test. Each of the five markers stands once in the stencil body, inside backticks, and neither the parent directive's nor the edit directive's Go code adds a `none`. Unverified: that the changed assertion fails when pathOrNone returns another word; check it by changing the word temporarily and running lym gate test ./internal/sheddriver."
---

The diff makes the change the board entry asks for.
`RenderTacklerPrompt` fills `none` for each of the four log paths when it is empty, so a stop with no trace directory gets its tackler.
The gate run of `./internal/sheddriver` in tier0 passed: 338 passed, 0 failed, 1 skipped.

### [LOW] The row with no log paths does not check how the paths render

**Location:** `internal/sheddriver/tackler_test.go:492`

**Issue:** The new row sets all four log paths to the empty string, and the shared loop then checks `strings.Contains(spec.Prompt, "")` four times, which is always true.
The row does catch the original bug, since the old code made `settle()` return an error.
It does not catch a fallback that renders another word than `none`, the word the prompt tells the tackler to read as absent.
The older report row has the same gap: its want is `` `none` ``, and line 65 of the stencil holds that text whatever the report path renders as.

## Focus answers

- **The new row's want-loop:** it checks only that a verdict came back and that no marker is left unfilled. See F1.
- **Routes from a stop to the judgement:** not a defect.
  - `settleFresh` hands all four paths to `RenderTacklerPrompt`, the only place they are used.
  - `settleExisting` and `attach` read none of them, and the attempt record does not store them.
  - The arbiter's `PromptInput` has no field for any of the four, and its own optional paths already read `none` when empty.
- **The stencil's header and reading order:** not a defect.
  - "Each of these five" covers the report, the trace copy, the stderr capture, the trace directory and the driver log, which are the five values passed through `pathOrNone`.
  - "Required non-empty" holds for the filled values, since `none` is what fills an absent path.
  - In the body, "The child traces under `none`" is settled by the line "A path reading `none` is absent."
