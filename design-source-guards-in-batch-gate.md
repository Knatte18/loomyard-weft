# Tier guard violations from a Webster batch surface only at the landing gate

`source-guards-in-batch-gate` · Task · enhancement, gate, webster · draft

Depends on: [`gate-reuse-green-tree`](design-gate-reuse-green-tree.md)

Imported from [issue #307](https://github.com/Knatte18/loomyard/issues/307).

## What happened

A test added by an early Webster batch broke the tier guard `TestTierTags_OneTierPerTestFile` (`cmd/lym/tiertags_test.go`).
No card or batch gate reported it.
A later batch's implementer noticed the failure outside its own batch, and no batch owned the fix.
It was fixed only by the Parent-Align merge fixer, after the landing gate failed.

## Why it is abnormal

The guard is marked `//lym:only parent-align finalize`, so skipping it in earlier gates is the configured behavior.
The cost is that a violation any batch can introduce, and that a source scan detects, surfaces after Webster has finished,
where it takes a fixer session and a second landing gate run to clear.

## What to do

Decide whether cheap source-scan guards such as this one should also run in the batch gate, at least over the test files the batch changed.
If the `//lym:only` restriction is intended to stay, close this.

---
Provenance: task `landing-queue-batch`, notes `webster-master.md`, `11-fabric-lock-backstop.md`.
