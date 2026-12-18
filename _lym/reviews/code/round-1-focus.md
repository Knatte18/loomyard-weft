---
round: 1
focus:
  - "Scope against the answer key: check that rows 1, 2, 3, 7 and 11 of the first table in docs/research/one-instruction-per-job.md are each settled in place in the diff, and that each of the five operator decisions (two tmux-tier rule places, Weaver OK over unrelated batch gate failure with listing, orch files lym bug on the board not via selfreport, 72-character title cap in spec and validate-description, shrinking repeat list) is landed where it applies. Settle whether any row or decision is missing or only partly done."
  - "Phrase table with the edit rule as its first row: find where it landed (pattern/PATTERN-one-job-text.md, PATTERN.md) and settle whether the edit rule is first and the table matches the report's shared texts."
  - "contracts/stencils/jobtexts_test.go and jobtexts_list_test.go: settle whether the repeated-line check really detects a new copy, whether the list of today's repeats can only shrink (a growing list must fail), and whether the tests still check what their names say. Check test economy."
  - "contracts/stencils/parentdirective_test.go lost about 60 lines: settle whether coverage was moved or dropped, and whether any check was loosened."
  - "72-character title cap: settle whether the spec wording and lym loom validate-description agree, and whether the diff touches the code that enforces it or only the text."
  - "Stencil wording and comment-convention compliance in the edited stencils (darn, gatefix, loom, sampler) and internal/heddleengine/placement-rules.md: settle whether the edits keep each stencil consistent with the shared text and with the PATTERN files, including the removal in pattern/PATTERN-stencil-ownership.md."
  - "Declared PATTERN changes landed: settle whether the new PATTERN entry is referenced from PATTERN.md and whether the removal of 8 lines from PATTERN-stencil-ownership.md leaves no dangling reference."
  - "Commit messages and departures: settle whether commit messages match the diff and any departure from the answer key is recorded."
---

Seed focus for round 1. The decision record has an empty Scope, Decisions and Acceptance section, so the Goal section is the answer key. Entries name places and questions only.
