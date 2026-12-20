# Farm gate run fails in go vet on an empty generated cgo file, with no test started

`farm-vet-empty-cgo-tier1` · Note · bug, farm, gate

Imported from [issue #524](https://github.com/Knatte18/loomyard/issues/524).

## What happened

A guard tier1 gate run on a farm machine failed in `go vet`, with no test started.
The note (the peer's host name is replaced by `<peer>`):

> The guard tier1 failure was a `go vet` error in the `tree-sitter-typescript` bindings (`_cgo_import.go:1:1: expected 'package', found 'EOF'`) on the farm machine `<peer>`, with no test started.
> The same command on the same tree passed on the same machine, so no change in this worktree caused it; an empty generated cgo file there is the likely source.

## Why it is abnormal

The gate reported a failure that the tree under test did not cause, and a fixer was spent on it.
The empty generated file is the note author's inference, not a confirmed cause.

## What to do

Find how a farm run can see an empty generated cgo file, for example a truncated build cache entry after an interrupted run or a machine stop.
Have the gate class a vet failure of this shape in a generated file as infrastructure, and retry it with that cache entry rebuilt.

Provenance: test-fold-hardencli/gate-fixer-darn-write.md
