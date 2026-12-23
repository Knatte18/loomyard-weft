# Move the review of the change description from Code-Review to Describe

Code-Review spent findings on the change description, and fixes were made to it,
but Describe then writes the description anew without reading that text, so the work was lost.
The reviewed description also named changed tests that no verify call had run, which the landed one mostly dropped.

## What changes

- Code-Review no longer raises findings about the description's text.
  Its rubric, full and brief, drops the items on the change description, the merge danger section and the changed tests left unrun.
  It still reads the description as evidence about the code,
  and the figure checks now apply to commit messages.
- Describe and its reviewer are given the list of changed tests left unrun.
  The description names them as not run,
  and the reviewer reports a listed test that the description leaves out.
- The check that a figure in the description comes from a command that reached the changed code
  moves to the Describe reviewer.

## Design decisions

The list holds the tests a passing verify call left unrun and no later one ran, so it is kept up to date across calls:

- A verify pass of the writer or of a fix step replaces the record, as before.
- A guard pass names no unrun tests, so it only takes off the tests its log shows as passed.
- Weaver's plan-level verify, when it passes and runs its call, replaces the record if the log names unrun tests,
  and otherwise only takes off the passed ones.
  A call that names none may not have looked for any.
- A passed test is matched by name within the exact import path of the listed directory,
  so a test of the same name in another package stays listed.

Known limit: a test that ran only in a test set skipped as already green is not in the log, so it stays listed.

The rubric assumes that every recipe naming it has a Describe step after the review.
A recipe without one needs a rubric that reviews the description.

The research study that proposed this, `retro-20261223-153109`, is marked as having its second proposal done.

## To check by hand

- That the Describe reviewer's list of unrun tests and its check for a missing one are enough:
  `contracts/stencils/landing/landing-template-describe-review.md`.
- That the recorded list reaching Describe is covered well enough:
  `describeTable` in `internal/loomcli/describewiring.go`, asserted in `internal/loomcli/wiringfamily_pairhub_test.go`.
- That Weaver's passing verify keeps every test that is still unrun, apart from the known limit above:
  `passedVerify` in `internal/weaverengine/verify.go`.

## Merge danger

**Door:** two-way
**Blast radius:** loom
