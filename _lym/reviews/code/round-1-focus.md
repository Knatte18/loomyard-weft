---
round: 1
focus:
  - "Behaviour parity of the reset and verify-gate moves (internal/webstercore/reset.go, clireset.go, verifygate.go and their callers in websterengine and webstercli): for each branch, do the choice, the order in which reads happen, the error returned on a failed read, the refusal words and the way forward match the base code?"
  - "Behaviour parity of the other moves (audit, merge, recordbatch, runlevel, classify and clioutcome in internal/webstercore, with their callers): are precedence between outcomes, lazy reads, side effects and words unchanged, and does each core input struct carry every fact the base code decided on?"
  - "Core rows against D2 and the first acceptance criterion: does every branch of each moved rule have a tier0 row with literal expected values that would fail if the choice changed, and is any choice D2 lists still decided in websterengine or webstercli?"
  - "Deleted engine tests (card 15), per deleted file and per trimmed case: is each rule the test proved held by a named webstercore row, flow step or lower-package test? Settle this by reading the named holder, including for cases the commit body sets aside as wording, trivial, internal misuse or covered by the redundancy report."
  - "Deleted CLI tests (card 21), same question: check each holder the commit body names, and the cases it says are no longer asserted or guard nothing critical, against D7's condition for deleting a test."
  - "Loosened-Check trailers on the cut commits: is every loosened or dropped assertion declared, and is each declared reason and holder true? Include kept tests whose assertions or expected values changed."
  - "The engine and CLI flows against D5 and D6: is every listed step present (including the tented reset step, its two refusals and the refusal-before-lock property), do steps assert outcomes and repository state rather than message text, and would each step fail if the wiring it covers broke?"
  - "Rigs, standing fakes and stand-ins (D3, D4): does any new test use a barred stand-in, does any hub or scratch-repository builder remain beyond the listed exemptions, is any helper left unused, and do new flows write gate and fabric config only through configengine.Set with t.Parallel and tiergate used as PATTERN-test-speed requires?"
  - "Edits outside the two packages (PATTERN-run-fsm, PATTERN-tent-exits, PATTERN-tent-git-writes, PATTERN-leaf-packages, docs/overview.md, docs/research, cmd/lym guard tables) and the touched doc.go files: does each statement and table entry match where the code and tests now are, with no reference left to a deleted test, fake or moved symbol?"
  - "Test-only code and seams: did the cut leave production functions, exported names or seams that only deleted tests reached, and did each lym:seam marker on a folded or deleted test move to the test that now reflects over the same declaration?"
  - "Comment convention and stated figures: do the new and edited comments and the commit messages follow the repository's rules, and do the counts they state (test lines, top-level tests, redundancy lines, builder caps) match the tree and each other?"
---

Seed focus for round 1, drawn from the decision record, the plan overview, the commit messages and the diff stat.
The diff itself has not been reviewed, so no entry states a verdict.

The record's later entries replace D11 and the acceptance criterion on `docs/benchmarks/test-redundancy.md`: that file is not edited, and the evidence is the per-task scratch report.
