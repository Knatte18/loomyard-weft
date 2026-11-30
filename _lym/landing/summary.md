# Keep burler fix keys from asking for messages; red-check changed tests

This changes the wording of two burler stencils, `burler-review-format.md` and `burler-step-fix.md`, to fix two defects.
There is no Go change.

**A reviewer could prescribe a step the fixer may not take.**
A `fix` key could tell the fixer to message the session that spawned the run, to have a `No test seam` entry recorded,
while the fixer template forbids that message.
A `BLOCKING` finding could then end up deferred although its code change had been made.

- A `fix` key names a change to the target, and never asks the fixer to message a session or to have one record anything.
- A finding that needs such a record is raised as class `decision`;
  its `fix` names the record and why the target needs it.
  A change to the target that the same defect needs is a separate finding.
- A fixer that still meets such a request drops that part and weighs the rest as usual.
  The finding is `fixed-differently` when the remaining change is made, and may still be disputed or deferred.
  With no change left it is `deferred`, unless disputed.

**A fixer could leave a test that asserts nothing.**
A passing test run does not show that a test fails without the code it covers.

- The fix step gains a red-check rule: after adding a test, or adding, changing or moving its assertions,
  the fixer breaks the covered code, runs that one test, confirms that it ran and failed, and restores the code.
  The fixer report names each test checked and how it failed, or says that it could not be run.
- A reviewer's `fix` that moves, widens or drops an assertion names as unverified that the test still fails
  once the covered code is broken.

The fixer template keeps its ban on messages: widening what the fixer may send was the alternative, and was not taken.
No test is added.
The behaviour is an agent following stencil text, and a test could only assert that the wording exists.

Root-Cause: the review format let a reviewer's `fix` key prescribe a message the fixer may not send,
and the fix step never required a test the fixer added or changed to be shown failing with its covered code broken.

Closes #315
Closes #312

## To check by hand

- No review or fix round has been run to see an agent follow the new wording.
- Open: `answerRoute` in `internal/shedadapters/bouncerdecision.go`, on a segment whose scope is closed
  (Code-Review is one), says that `lym loom decision add` refuses and sends the call to a board note.
  `decision add` still takes a bug's `No test seam` or `No bug fixed` entry that changes nothing else.
  A `decision` finding asking for that record therefore arrives with directions that point away from it.
  Fixing this needs a Go change, which is outside this one.

## Merge danger

**Door:** two-way
**Blast radius:** burler
