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


## From issue #348

Imported from [issue #348](https://github.com/Knatte18/loomyard/issues/348).

**What happened:** a card added a raw `os.Symlink` call in production code and passed its card gate.
The agent found it only by running `lym gate test --tier 0 ./cmd/lym` by hand.
The same run later found that the tier-purity guard in `cmd/lym` is not run by the card gate either.

**Why it is abnormal:** the card gate runs no guard step, and `TestFslinkOnly_NoRawLinkCalls` in `cmd/lym/fslinkonly_test.go` is marked `//lym:only parent-align finalize`.
A break of that guard is therefore first reported at landing, long after the card that caused it, to a fixer without the card's context.

**What to do:** run the cheap tier0 guards in the card gate, or reconsider why a fast source scan such as this one is landing-only.
Related open issues cover other guards the card gate misses; this one adds a guard that is held back until landing.

Provenance: task slug `farm-tier-run`, note `weaver-07-farmserve-runs-a1.md`.
