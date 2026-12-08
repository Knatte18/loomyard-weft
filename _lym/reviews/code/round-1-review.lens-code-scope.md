```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record and checked for scope gaps in both directions.

**Decisions.** The record is a decision record alone with no `Added after Discussion` entries. Its `## Goal` makes two points:
- **G1:** `decision add` writes a multi-line `--decision` or `--rationale` so that a block construct on its first line stays one, for example by putting the text on the line after `Decision:`.
- **G2:** If it does not, it refuses with an error that names the unbalanced fence.

**Changes and what they trace to:**
- **C1** is the new `labeledParagraph`, plus the entry format in `insertDecision` that calls it (`internal/discussionparser/append.go:144-145`, `:183-192`). A multi-line text now starts below its label after a blank line, and a one-line text keeps the same-line form. It traces to G1.
- **C2** is the open-fence refusal: `fenceLeftOpen` and the loop in `insertDecision` (`append.go:138-142`, `:194-199`). It traces to G2.
  - The refusal also catches a fence left open anywhere in the text, not only on the first line. The `## Seen` complaint is that an open fence surfaces as section-missing findings that never name the fence, and this case causes that same symptom. The design-decision bullet in `_lym/landing/summary.md` names this choice. I read it as within the entry's ask, not new scope.
- **C3** is the doc comments: `AppendDecisions` and `insertDecision` in `append.go:62-65` and `:109-111`, plus `doc.go:10-11`. They are forced by C1 and C2, because they describe the new layout and the new error.
- **C4** is the test changes in `append_test.go`. The new row in `TestAppendDecision_AppendsAtEndOfDecisionsSection` pins C1. `TestAppendDecision_RefusedFieldWritesNothing` gains two fence rows, which pin C2, and its rename and error-prefix assertions come with that reshaping.

**Decisions and the changes that build them:**
- G1 is built by C1, and its doc lines are in C3.
- G2 is built by C2, and its doc lines are in C3.

**Findings:** none. Every hunk traces to G1 or G2 or is forced by a change that does, and no goal point is left unbuilt.

I made no tool calls and created no throwaway repositories.
