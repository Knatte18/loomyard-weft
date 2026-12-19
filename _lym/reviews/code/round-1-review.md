---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/darn/darn-fragment-bug-entry.md:7
    summary: The bug-entry fragment's test requirement and its Root-Cause trailer paragraph still apply without exception, so they contradict the new prose-only sentence.
    fix: "In contracts/stencils/darn/darn-fragment-bug-entry.md, make three changes. (1) Line 7 reads `The task's board entry is labelled `bug`, so the fix's test must fail before the fix.` Scope it to a fix that changes code, for example `The task's board entry is labelled `bug`, so a fix that changes code needs a test that fails before the fix.` (2) Move the new two-line prose-only sentence (now lines 17-18) to sit before line 16, `When the diff adds or changes no test, it holds your handoff ...`, and open line 16 with `Otherwise, when the diff adds or changes no test, ...`, so the hold rule no longer reads as covering a prose-only diff. (3) In the Root-Cause paragraph, change `records the cause its test confirmed` to `records the cause its test confirmed, or for a prose-only fix the defect in the prose,` and widen the template from `<the defect in the code that the failing test confirmed>` to `<the defect the fix removes: in the code, as the failing test confirmed, or in the prose>`. Keep the trailer itself: the Code-Review rubric still requires `Root-Cause:` on every bug fix."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/recipes/darn-recipe.yaml:136
    summary: The comment above the `red-first` gate row lists every way the gate passes except the new prose-only pass.
    fix: "In contracts/recipes/darn-recipe.yaml, add one sentence to the comment above `- name: red-first` (lines 136-145), after the clause that ends `recorded the same way under a title opening \"No bug fixed\".`: `# A diff from the merge base that changes only prose, every path a .md file, passes with no record.` Keep each comment line as long as its neighbours."
---

The diff does what the amended board entry asks for.
`gateslot.ProseOnly` judges the changed paths in code, and `exempt` reaches the prose-only pass only after the label and record checks.
`ChangedPaths` runs with `--no-renames`, so renaming a code file to `.md` still lists the code path and does not pass.
The two new rows sit in the existing table test, and the prose row fails without the change: its command exits 4 and `wantRan` is false.
Production wiring hands the gate the same `Env.VerifyMergeBase` the verify gate gets, so a darn pair run gets a non-nil reader.
The fragment and the Discussion spec state the pass.
What remains is wording elsewhere in the fragment and in the recipe comment that the new pass leaves stale.

### [MEDIUM] Bug-entry fragment contradicts its new prose-only sentence

**Location:** contracts/stencils/darn/darn-fragment-bug-entry.md:7
**Issue:** The fragment opens by saying the fix's test must fail before the fix, with no exception.
It states the rule that a diff adding no test holds the handoff before the new sentence that exempts a prose-only diff.
Its Root-Cause paragraph asks for "the cause its test confirmed" in a template that names "the defect in the code that the failing test confirmed".
A prose-only fix has no test and no defect in code, so the writer the board entry wants to ask nothing meets text it cannot follow.
That is the agreement the focus asked about in its third item.

### [LOW] darn recipe's red-first comment omits the prose-only pass

**Location:** contracts/recipes/darn-recipe.yaml:136
**Issue:** The comment lists each way the red-first gate passes: no `bug` label, `No test seam`, `No bug fixed`, and a language row whose kind is `none`.
It leaves out the new pass, and its statement that a diff adding no test holds the run now has that exception unstated.

## Rejected

- A `.md` file a hub's code embeds or a test parses counts as prose. The board entry names a stencil, which is runtime prompt text, as prose, and no production `//go:embed` in this repository names a `.md` file.
- A merge base read error now fails a bug entry's red-first gate. In the darn recipe the verify row runs first and returns the same reader's error, so no run that used to reach the check now fails.
- `README.MD` and other upper-case extensions need a test. That errs on the safe side, and the board entry names `.md`.
- Merge danger blast radius `loomshed`. The diff changes no record, board format or config meaning, and the one behaviour that can break is the red-first gate, which lives in `loomshed`.
