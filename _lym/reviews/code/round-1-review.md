---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-stencil-ownership.md:61
    summary: "The Engine blocks section still says without exception that a Codex copy says what the Claude copy says, while the Edit directive section now admits a rule that stands in one engine's copy alone."
    fix: "In pattern/PATTERN-stencil-ownership.md, change line 61 from \"- A Codex copy says what the Claude copy says in Codex's terms:\" to two lines: \"- A Codex copy says what the Claude copy says in Codex's terms,\" and, indented two spaces, \"apart from a rule that works around a fault of the Claude engine's own tool:\". Leave the list of terms below it and the sentence the diff added under Edit directive as they are."
---

The added directive line makes the change the board entry asks for, in the right copy.
One neighbouring statement of the invariant was left without the new exception.

### [LOW] The general engine-block rule still demands an equal Codex copy

**Location:** `pattern/PATTERN-stencil-ownership.md:61`

**Issue:** The edit directive is an engine block, so the bullet "A Codex copy says what the Claude copy says in Codex's terms" covers it.
The diff puts a rule in `contracts/stencils/engine/claude/edit-directive.md:12` that the Codex copy does not hold,
and states the exception only at line 106, under "Edit directive".
A reader who follows the general bullet would find the Codex copy incomplete.

## Focus answers

- **Does the sentence avoid the fault in each Edit shape?** Yes.
  - A replacement that ends on a space takes the following token in both strings, which is the remedy the record reports.
  - A deletion keeps that token as the whole or the end of `new_string`.
  - A string that ends at a line's end without a space does not trigger the rule, and one that ends on a trailing space can extend over the newline.
  - A space that is the last character of the file has no token after it.
    The record reports no such case, and Write still replaces the whole file.
- **Do the invariant statements agree?** `internal/editdirective/doc.go` does: its "every rule above" list does not hold the new rule, and the next line states the exception.
  `pattern/PATTERN-stencil-ownership.md` does in its "Edit directive" section, but not in "Engine blocks" (F1).
  No test read compares the wording of the two copies.
- **Is the Claude copy alone the right home?** Yes.
  The record places the fault in the harness's Edit tool, and the Codex copy edits with `apply_patch`.
  The searches found no other shipped text that states the rule.

No test was run for this review; the statements about tests come from reading them.

## Rejected

- The line covers `old_string` too, although the record reports a drop only in `new_string`: the board entry asks for both strings, and both must end alike for the remedy to work.
- No commit carries a `Root-Cause:` trailer: the board entry says the behavior is not of lym code and asks for an instruction line, so the diff fixes no bug of this repository.
- No test covers the new line: the test-economy rule admits no test that asserts a stencil's static prose.
