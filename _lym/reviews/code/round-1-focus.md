---
round: 1
focus:
  - "Rule coverage in pairteardown hand-over and leftover tests (439897ad1, 578ad1e5b): map each removed or folded step, including the run-at-Land, local pause intent, orphan pair, review pair and bench removal cases, to the assertion that now checks its rule. Does any rule go untested, or pass for a different reason than its name says?"
  - "Shared state in the folded pairteardown flows: with one primed pair template and one task's five pairs, can an earlier step's commits, pushes, records or removals satisfy or mask a later step's assertion, especially a refusal or a nothing-left-to-do one? Check what the added prime records push changes for the steps after it."
  - "Rule coverage in the beamcli merged dobby flow (44b6fcb89): compare every case and assertion removed from dobbypairanchor_test.go and dobbyrelay_test.go against the new flow, including negative assertions and cases that needed a pair or a fresh hub. Is each still exercised on a state where it can fail?"
  - "Isolation in beamcli ownerarchive, intake deps and beam land deps tests: does running both archives over one hub copy, or copying the task or beam hub in place of the removed templates, change what either test proves?"
  - "loomcli template replacement (06b9318e0): do the local landing, parent push and await tests still start from the preconditions they assert on when copied from the queue hub or pair hub, for example the number of pairs, what origin holds and whether the prime branch is pushed?"
  - "Comments, test names and helper docs in the changed test files: do any still describe a removed template, a separate test or a per-step pair that the diff no longer has, and do tier build tags and file names still match what moved?"
  - "Scope and claims: the diff should stay out of internal/gitrepo and production code, per the added decisions. Do the commit messages match the diff, including the count of templates dropped and any departure from the record's change list such as the shared hub per test binary?"
---

Seed focus drawn from the decision record and the four commit messages with their file stats; the diff itself has not been reviewed.
The record's added decisions accept cuts below the one-third bar, so the focus is on whether rules stayed tested through the folding.
