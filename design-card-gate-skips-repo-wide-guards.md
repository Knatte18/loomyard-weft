# Card gate passes a card that breaks a repository-wide guard, found only at the batch gate

`card-gate-skips-repo-wide-guards` · Note · bug, gate, webster

Imported from [issue #328](https://github.com/Knatte18/loomyard/issues/328).

## What happened

A plan card told the implementer to write a test using a name that a repository-wide vocabulary guard rejects in that package.
The card gate passed, because it runs tier0 over the card's own packages only.
The break surfaced later, at the batch gate's guard step.
The fix added a new helper that later cards in the same plan also had to use.

## Why it is abnormal

A card can pass its own gate while breaking a guard that the batch gate is certain to run.
The failure then arrives after the card is considered done, and neither plan writing nor plan review flagged the conflict.

## What to do

Run the cheap repository-wide guards in the card gate as well as the batch gate,
or have plan writing and plan review check the names a card prescribes against those guards.

Provenance: task `fabric-core-pull-replay`, note `01-shed-status-bytes-test.md`.


## From issue #341

Imported from [issue #341](https://github.com/Knatte18/loomyard/issues/341).

**What happened:** a card moved a scratch-directory write to a new file, which broke the uncontained-write guard test in `cmd/lym`.
That card's gate passed.
The next card's gate found the failure.

**Why it is abnormal:** the failure was charged to a card that did not cause it, and was handed to a fixer with no context on the change.

**What to do:** have each card gate run the repository-wide guard tests, including those that live outside the packages the card touches.

Provenance: task `fabric-core-add-clone`, notes `11-clone-flow.md`.
