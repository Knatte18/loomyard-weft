# Burler reviewer's fix key can require a parent message the fixer is forbidden to send

`burler-fix-key-parent-message` · Note · bug, burler, stencil

Imported from [issue #315](https://github.com/Knatte18/loomyard/issues/315).

## What happened

In a Code-Review round, the burler reviewer wrote a finding on a `bug` entry whose `fix` key told the fixer
to ask the parent, with `lym creel post --parent --expect-reply`, to record a `No test seam` entry.
The fixer could not carry that step out:
`contracts/stencils/burler/burler-template-fixer.md` forbids any message about the review
except the one flag on a mistaken or redundant parent ruling.

The friction note says:

> F2's `fix` key told the fixer to ask the parent to record a `No test seam` entry with `lym creel post --parent --expect-reply`.
> The fixer prompt forbids any message about the review except the one flag on a mistaken ruling, so that step could not be carried out.

The fixer report disposed of the finding as `deferred`:

> the parent's No test seam entry is not recorded and was not asked for: this session may message the parent only to flag a ruling.

## Why it is abnormal

The reviewer can prescribe a step the fixer is forbidden to take.
Here a BLOCKING finding was deferred and went on to the arbiter, although its code change had been made;
only the record entry was missing.

## What to do

Make the two stencils agree. Either:

- tell the reviewer, in `contracts/stencils/burler/burler-review-format.md`, that a `fix` key never asks the fixer
  to message anyone, and say how a finding that needs a parent record is classed and routed; or
- let the fixer send the `No test seam` request when a `fix` key calls for it,
  as an exception in `burler-template-fixer.md`.

## Provenance

Task `darn-asks-parent-for-test-run`; note `burler-code-r1.md`.
