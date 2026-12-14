# Scope fabric's destruction gate to deletions and name the other guards

`PATTERN-fabric-boundary` said every executor in `internal/fabricengine/destroy.go` checks containment, ownership,
dirtiness and force, with three exceptions.
That was not true: ref moves, index and worktree resets and several file writes and removals there run without those checks.
This change corrects the rule text to match.
No code behaviour changes; only the two pattern files, the package doc and doc comments are edited.

## Design decisions

- The four checks bind the deletion of a path or a branch, locally or on a remote.
  The three existing exceptions are unchanged.
- Some ref, index, worktree and file primitives run outside the gate.
  Each meets a guard of its own, named in its doc comment.
  `PATTERN-fabric-boundary` lists the kinds of guard rather than one guard per primitive.
- The package doc and `PATTERN-fabric-core` now say an executor runs the gate or meets such a guard.
- The doc comments of `unstageTree`, `readHeadIntoIndex`, `removeTentFile`, `removeStageIndex` and `removeStageDir`
  now state a guard their callers hold.

## To check

- In the new bullet of `pattern/PATTERN-fabric-boundary.md`, check that the ungated rule does not cover gated executors.
  It must say only "some" ref-moving and resetting primitives skip the gate,
  since others, such as `resetHardTo` and `updateRemoteBranch` in `destroy.go`, run it.

## Merge danger

**Door:** two-way
**Blast radius:** docs
