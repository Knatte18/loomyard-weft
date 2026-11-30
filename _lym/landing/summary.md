# Keep review fix keys in the fixer's reach; red-check tests a fix changes

Two gaps between the review half and the fix half of a review round:

- A reviewer could write a `fix` key that told the fixer to message the parent to record an entry, such as `No test seam`.
  The fixer may send no message about the review except its one flag on a mistaken or redundant parent ruling, so it deferred the whole finding.
  The finding's code change had already been made, but it still went on to arbitration.
- A fixer could apply a `fix` key that moved a test's only assertion to a point where another code path already produced the asserted effect.
  The test then passed whether or not the code it covered worked, and the gate could not tell.

## What changes

`contracts/stencils/burler/burler-review-format.md`:

- A `fix` names a change to the target and never asks the fixer to message a session or to have one record anything.
  A finding that needs a record the run's parent makes, such as a `No test seam` or `No bug fixed` entry, is raised as class `decision`, with a `fix` naming the record and why it is needed.
  Decision-class findings already go to the parent rather than the fixer, so the request reaches the one session that can act on it.
  A change to the target that the same defect also needs is a separate finding of its own class, which the fixer fixes.
- A `fix` that moves, widens or drops a test's assertion names as unverified that the test still fails once its covered code is broken.
  The fix step already makes the fixer check an unverified fact in the code before it applies the change.

`contracts/stencils/burler/burler-step-fix.md`:

- A `fix` key that still asks for a message gets that part deferred with the reason, and the fixer makes the rest of the change.
- A new red-check rule covers each test the fixer adds, and each test whose assertions it adds, changes or moves.
  The fixer breaks the covered code, runs that one test through `lym gate test` and confirms it fails, then restores the code before committing.
  It names each test checked in the fixer-report.
  A test that still passes with its code broken gets its assertions changed until it fails.
  When the round has no gate, the fixer names the test as not red-checked.

## Design decisions

- The review format's rule was chosen over an exception in the fixer seat for the parent request.
  The fixer seat keeps its single message channel.
  The existing routing of decision-class findings to the parent delivers the record request without a new message path.
- The red-check sits in the fix step rather than in the self-check, since a round that names no fixer fan has no self-check.

## Merge danger

**Door:** two-way
**Blast radius:** burler
