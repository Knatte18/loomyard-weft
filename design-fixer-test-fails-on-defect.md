# burler fixer is not told to check a changed test still fails with the defect in place

`fixer-test-fails-on-defect` · Note · enhancement, burler, stencil

Imported from [issue #312](https://github.com/Knatte18/loomyard/issues/312).

## What happened

In a Code-Review fixing round, a finding's `fix` key proposed moving a test's only assertion of a behaviour to a later point in the test.
At that point another code path had already produced the asserted effect, so the test no longer failed without the code it was meant to cover.
The fixer applied the change as proposed and did not run the test with the defect in place.
The fix self-check fork caught the vacuous test.

## Why it is abnormal

`contracts/stencils/burler/burler-step-fix.md` has the fixer weigh each finding's premise and its proposed change,
but nothing in it asks the fixer to show that a test it added or changed still fails when the covered code is broken.
A passing gate cannot tell a vacuous test from a sound one, so only a later reader can catch it.
A round that names no fix fan has no self-check to do so.

## What to do

Add a rule to the fix step: after adding or changing a test's assertions, break the covered code, run that one test through `lym gate test`, confirm it fails, and restore the code.
Consider asking the same of a reviewer whose `fix` key moves or weakens an assertion, or have it name the fact as unverified.

Provenance: task `autonomy-refusal-own-tick`, note `burler-code-r1.md`.
