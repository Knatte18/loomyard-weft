# Card gate's cold fixer leaves an edit uncommitted, which lands in the card's commit

`cold-fixer-uncommitted-edit` · Note · bug, gate, webster

Imported from [issue #487](https://github.com/Knatte18/loomyard/issues/487).

## What happened

A card gate's cold fixer edited a file outside the card's work and did not commit it:

> The gate's cold fixer raised its `choicePeriod` in `farmchoice_test.go` and left the edit uncommitted, so it went into the card's commit.

In another card of the same run the fixer's change was committed separately, as `16: farm-packages-move (fix)`.

## Why it is abnormal

The card's commit holds a change the card does not describe, so history and review attribute the fixer's edit to the card.

## What to do

After the cold fixer returns, commit what it left uncommitted as the card's `(fix)` commit before the card's own commit is made, or refuse to go on while its edits are uncommitted.

Provenance: lymnet-farm-layer/weaver-09-link-channels-a1.md, lymnet-farm-layer/weaver-16-farm-packages-move-a1.md
