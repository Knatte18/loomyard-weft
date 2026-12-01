# A before checkout is released before code review, so a measurement that review fixes make stale cannot be redone

`before-checkout-freed-early` · Note · bug, webster, burler, stencil

Imported from [issue #359](https://github.com/Knatte18/loomyard/issues/359).

## What happened

A run had a before/after measurement as one of its plan cards.
The card needed a second checkout of an older commit, which the implementer asked its parent for, since it creates no worktree of its own.
When the card was done, the implementer reported that it was finished with the checkout and that it could be removed.
The checkout was then removed.

Code review ran afterwards.
Its fixes changed code and tests, so the measured "final tree" was no longer final, and a review finding asked for the measurement to be redone after every other fix.
The checkout still existed when the fix round started and was gone when the measurement came due.
The fixer could apply only a fallback: say in the report which later commits its figures leave out.
The re-measurement was deferred.

## Why it is abnormal

A measurement of the final tree is placed before the step that still changes the tree, so any review fix to the measured code makes it stale.
The resource the redo needs is released when the card ends, not when the review loop ends, and nothing records that a later round may need it.

## What to do

- Keep a parent-supplied before checkout until the part's review loop ends: have the implementer and orch stencils say so, or have lym track such a resource and release it at that point.
- Consider letting a plan mark a measurement as due after review, so that it measures the tree that lands.

Provenance: task `fabric-core-records-guards`, note `burler-code-r1.md`.
