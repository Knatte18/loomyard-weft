---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/rubric_test.go#TestLoomRubrics
    summary: The new commentSkill column asserts that the rendered Code-Review rubric contains the literal `scribe:code-quality`, which pins a stencil's static prose against PATTERN-test-speed's Test economy rule; the goal does not ask for this test change either.
    fix: "In contracts/stencils/rubric_test.go, revert the test to its review-base form. Delete the file-header line 4 (\"// It also pins that the Code-Review rubric holds comments to scribe's comment skill.\"). In the TestLoomRubrics doc comment, delete the bullet line \"//   - a rubric that judges comments names the skill it holds them to.\" and end the preceding line (\"...uses the OS separator;\") with a period instead of the semicolon. Delete the struct field commentSkill and its comment, drop the trailing fifth value (\"\" or \"`scribe:code-quality`\") from each of the four table rows, and delete the `if tt.commentSkill != \"\" && !strings.Contains(got, tt.commentSkill)` block. In _lym/landing/summary.md, delete the `contracts/stencils/rubric_test.go` bullet under ## Changes and the design-decision bullet that begins \"The test pins the pointer\". Unverified: no other test still fails if the rubric loses its scribe pointer; that is intended, since the rule says review guards the wording."
---

### [BLOCKING] Test pins the rubric's static prose

**Location:** `contracts/stencils/rubric_test.go:51-52`, `:54-57`, `:108-110`, header line 4, doc-comment line 39

**Issue:** The diff adds a `commentSkill` column to `TestLoomRubrics` and asserts that the rendered `loom-rubric-code-review` contains the literal `` `scribe:code-quality` ``.
That string is prose written into the stencil.
A grep of non-test Go under `internal`, `cmd` and `contracts` found no code that fills, reads or names it, and the review-base rubric does not contain it, so the assertion checks wording only.
`pattern/PATTERN-test-speed.md`, section Test economy, says: "No test pins a stencil's static prose."
It allows a stencil test to pin only a marker set, a Fill round-trip, a Go-filled marker's position, a value Go fills, reads or names, a fragment Go chooses, or a rule across a stencil family, and it ends with "Review guards the wording."
The rubric's Test economy dimension lists "a new assertion on the static prose of a stencil" as a finding.
PATTERN-test-speed is a listed constraint, so the violation is BLOCKING.
The code-scope lens also found that the goal asks only for the rubric sentence change and names no test, so the test hunk has no source in the answer key.
That is the same hunk with the same fix, so it is merged here.
The change description's `rubric_test.go` bullet and its "The test pins the pointer" design decision describe this hunk, and both go when it goes.

## Rejected

- code-scope's LOW `scope` finding on the same `rubric_test.go` hunk is a duplicate of F1, which has the same site and fix, so it is merged into F1.

## Holistic notes (no finding)

- Focus 1: the bullet now replaces both goal sentences with one sentence, split over two lines at the semicolon, which is a semantic line break.
  It says comments follow scribe, and that the style of the surrounding code is never a reason to depart from it.
  The line-width and line-break sentences are unchanged.
  It reads as one bullet.
- Focus 2: moving from "doc comment" to "comment" matches the goal's own words, "new and changed comments follow scribe".
  The bullet names `scribe:code-quality` and the comment skill of the diff's language, as the goal describes.
- Focus 3: the assertion fails against the base text, since the base rubric does not hold `scribe`, but it is forbidden by the rule (see F1).
  The header and doc-comment additions go with it.
- Focus 4: no sibling holds the old rule.
  The brief rubric lists only the dimension name, which is unchanged.
  `docs/code-comment-conventions.md` already names scribe as the operative rule.
  No other stencil, spec or pattern file restates "the target repository's own standard".
- Focus 5: the body of commit 61c738f88 matches the stencil change.
  Its `Root-Cause:` trailer names the defect the diff removes: the bullet's old standard of the target repository's conventions and the surrounding code.
- Merge danger: `two-way` and `review` hold, because the diff changes only reviewer prompt text and a test.
