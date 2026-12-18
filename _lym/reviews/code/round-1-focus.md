---
round: 1
focus:
  - "internal/haltnote/haltnote.go and its reader: does a reason with line breaks round-trip through write and parse, including a reason holding its own yaml fence or a fence longer than the note's default? Is the chosen fence always longer than any fence run inside the report?"
  - "internal/loomcli/halt.go: is newline loss fixed at the point where it occurs, and do one-line reasons (gate failure, decision halt) still write exactly as before?"
  - "internal/loomcli/arm.go and cli.go: does validate-description now find the anchor from any subfolder of the worktree, and where it still refuses, does the message name the expected folder and the env -C way forward?"
  - "internal/shedengine changes (run.go, shed.go, step_test.go, doc.go): are they within the scope of the two issues, or do they stray beyond the answer key?"
  - "Tests: do halt_test.go, haltnote_test.go, wiringfamily_pairhub_test.go and step_test.go still check what they claim, and does a test cover a multi-line reason with an inner fence and a subfolder run?"
  - "docs/overview.md and the doc.go files: do they match the new behaviour, and do comments follow the repository's comment conventions?"
---

Seed focus for round 1, drawn from the record's two fixes and the diff's file list.
