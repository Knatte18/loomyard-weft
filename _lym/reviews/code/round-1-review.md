---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/boardengine/intake.go:151
    summary: "The mismatch refusal gives the count difference as the exact number of new comments, which is too low when a comment was also deleted, so an operator who follows it can leave a new comment unread."
    fix: "In `vettingOutdated` in internal/boardengine/intake.go, change the format string \"the newest %d came after the vetting\" to \"at least the newest %d came after the vetting\". The row in internal/boardcli/intake_test.go that asserts \"the newest 1 came after the vetting\" by substring still matches, so no test changes."
  - id: F2
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: plugins/ly/skills/board/SKILL.md:289
    summary: "No operator-facing text says that `vetted_comments` counts lym's own import pointer comments, which `list --full` leaves out, so a count taken from that listing is refused as if new comments had come."
    fix: "In plugins/ly/skills/board/SKILL.md, in the bullet on an issue that waits for the operator's vetting, after the sentence that ends \"and it becomes an ordinary note.\", add on its own line: \"That number is every comment GitHub shows on the issue, lym's own pointer comments included, which `list --full` leaves out.\" Leave the `intake import` help as it is: its Long text is close to the 2000-byte cap in cmd/lym/clitree_test.go."
  - id: F3
    severity: NIT
    class: scope
    origin: "lens:code-scope"
    location: internal/boardcli/doc.go:106
    summary: "Shortening the `intake import` help dropped the fact that a fold's printed slug is the entry folded into, and no other document states it."
    fix: "In internal/boardcli/doc.go, directly above the line that opens \"`intake import` judges the issue's authors\", add the comment line: \"// `intake import` prints the slug of the entry it wrote, which for a fold is the entry folded into.\""
---

The diff makes the change the board entry asks for.
The payload carries the count, the import is refused on any other count with nothing written, and the refusal names the new comments as the way forward.

The tier0 tests of `internal/boardengine`, `internal/boardcli` and `cmd/lym` pass on this tree: 1850 passed, 0 failed, 33 skipped.
The changed real-GitHub test in `internal/beamcli` was judged by reading only.

Verdicts on the focus entries:

- **Comparison and refusal:** no defect in the decision itself.
  `importIssue` compares every given count with the fresh read's, and a pointer keeps a count of 0 apart from a missing one.
  An import with no count behaves as before for a trusted issue and is refused for an outsider's.
  The wording gap is F1.
- **Tests:** they still check what they say.
  `TestIntakeOutsiderIssue_StaysOffTheBoardUntilVetted` covers a missing count, a lower one, a higher one and a match.
- **Documents:** every one uses `vetted_comments` and describes the refusal as the code does.
  Both `doc.go` files state the accepted gap.
  The gap in what the number counts is F2.
- **Scope:** every change traces to the entry or is forced by one that does, apart from the dropped help fact in F3.
  No use of the old key or field is left.

### [LOW] The refusal can undercount the new comments

**Location:** `internal/boardengine/intake.go:151`

**Issue:** `vettingOutdated` computes the new comments as the current count less the vetted one.
Say the operator vets three comments, then one is deleted and two are added.
The fresh read finds four, and the refusal says "the newest 1 came after the vetting" and has the operator read "the new comments".
An operator who reads only that one and then passes 4 lets the other unread comment onto the board.
The message also asks for a vetting of "the issue as it now stands", and the case needs a deletion, so the severity is LOW.

### [LOW] What the count includes is stated only in Go comments

**Location:** `plugins/ly/skills/board/SKILL.md:289`

**Issue:** `inboxIssue` counts every comment it read, import pointers included, while `intakeList` prints only the comments `carriedComments` keeps.
The skill describes the number as "the number of comments the operator read" and says elsewhere that `list --full` leaves the pointers out.
An operator who counts from that listing gives a number that is too low, and the refusal then names new comments that do not exist.
This reaches only an open, unrecorded issue that carries a pointer, such as one reopened after its entry was removed.
The import fails safe.

### [NIT] The help lost what a fold's slug names

**Location:** `internal/boardcli/doc.go:106`

**Issue:** The base help said "the slug being the entry folded into for a fold".
The diff cut that clause to fit the cap on help text, and neither package doc nor the board skill states it.
The cap's own failure message says to move the long page into the package doc.

## Rejected

- A negative `vetted_comments` is refused with an odd message (lens code-correctness, NIT): the import is refused and nothing is written, so a range check would guard only the wording for an input no one has reason to give.
- The help's "the printout" in place of the listed error fields (part of a lens code-affected-set NIT): the sentence before it lists those fields, so nothing is lost.
