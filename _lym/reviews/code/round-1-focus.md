---
round: 1
focus:
  - "The answer key includes the board entry's section 'Changes to D2' (`lym board get` on cut-fabriccli-tier0), which the record's last 'Added after Discussion' entry says wins over D2 and over any test fate under it, D5 included. Judge every deletion against both additions, not against D5's lists alone."
  - "Changes to D2, item 1: for each deleted test and row, did it alone guard against a record or a run state written wrong? Look at the removed TestRemover rows for settling a pending-teardown record, skipped-remote and ended verdicts, and at the anchor_test.go cases on change records and restarts after a failed move."
  - "Changes to D2, item 2: for each deleted refusal (TestRemoveVerdict, TestRemover, TestHibernateDaemonLive, TestChangeAnchor, TestSandboxedRoleGuard, TestCommand_RefusesBeforeAnyHubWork, the merge and merge-stage tests, and the clone, reconcile and envelope tests), which kept test drives the same refusal through the same verb? A table over a pure rule, or a role-guard walk, may not show that the verb asks it."
  - "Changes to D2, item 2, on fakes: the fakes in remove_test.go and anchor_test.go lost fields or behaviour. Was that done for every test that set the field, and is any fake member or seam left that no kept test reads?"
  - "remove_test.go and anchor_test.go: does each kept row still check what its name and the file header say, now that call order, request fields, steps and error texts are no longer all asserted? Check the rows D5 names for TestRemover and TestChangeAnchor, including whether a failing check could still pass for the wrong reason."
  - "Commit message: compare each Loosened-Check line with the diff (test names, row counts, what is said to remain covered, and by which kept test), and check that every deleted or weakened test has a line. Also check D2's and D12's demands on the change description: kept unlisted tests named with their risk, and production lines, test lines, top-level tests and tier1 git calls before and after."
  - "Scope and leftovers: does every remaining tier0 test in internal/fabriccli match D5's kept list or a stated D2 ground, is every tier0 entry of the Goes list gone, and does any comment, doc, pattern background, guard list, filelength_test.go entry or test-only production function still refer to or depend on something deleted?"
---

Seed pass: no round has been judged. The diff is one commit that deletes about 2,100 test lines and adds 140, so the main risk is a guard lost without replacement.
