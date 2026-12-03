---
round: 1
focus:
  - "Scope against the amended entry: it asks to move the dobbyengine intake seam tests onto the real beamcli wiring wherever the seam is not GitHub. The diff leaves internal/dobbyengine/intake_test.go unchanged, adds a beamcli test and inventory rows, and the change description gives reasons for keeping the harness closures and leaving Post uncovered. Settle whether that makes the change the entry asks for, seam by seam, checking the stated reasons (unexported intake step, import direction, Post needing a live session) against the code and the repository's own testing rules."
  - "internal/beamcli/dobbyintake.go: unrecordedOpenIssues now reads GitHub before loading the board, and the filter moved into unrecordedIssues. Settle whether failure and ordering behavior stays sound, including an issue recorded on the board while the GitHub read runs, and whether the amended entry's ask to test the unrecordedOpenIssues filter and bugNotes over a writer-written board is met."
  - "internal/beamcli/dobbyintake_integration_test.go: settle whether the test checks everything its doc comment and inline comments state (the NoteView fields ignored in the comparison and what is said to check them, the recorded-issue filter for an import and a fold, the done note, non-bug note and bug task), whether any expected value is computed by the code under test, and whether its setup writes the board and config only through their owners' writers at the tier the repository assigns such a test."
  - "docs/research/no-fake-other-modules/mail-board.md: settle whether the two added dobbyengine rows are accurate about the harness closures, their owners, their class values and what the new beamcli test drives, and consistent with the table's other rows and the document's own rules."
  - "_lym/landing/summary.md: check its claims against the diff and the code, and its Merge danger door and blast radius against what the production change in beamcli can reach."
---

Seed focus drawn from the amended board entry, the diff over the review range and the change description.
