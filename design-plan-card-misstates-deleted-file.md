# Plan card misstated a deleted test file's contents and coverage was silently lost

`plan-card-misstates-deleted-file` · Note · bug, loom, stencil

Imported from [issue #329](https://github.com/Knatte18/loomyard/issues/329).

## What happened

A plan card said a test file held only the rows that were moving elsewhere, so the file could go.
The file also tested an unexported rendering helper that the new location cannot reach.
Those rows were dropped with the file, and the helper's output format was left with no direct test.

## Why it is abnormal

The plan stated what a file to be deleted contains, the statement was false, and no plan stage or card gate caught it.
The result is a silent loss of test coverage.

## What to do

When a card deletes or empties a test file, have plan writing list every test in it with where each one goes,
and have plan review or the card gate compare that list with the file.

Provenance: task `fabric-core-pull-replay`, note `06-replay-classification.md`.
