# Name the guards of fabric's ungated ref, index and worktree primitives

The Destruction chokepoint section of `pattern/PATTERN-fabric-boundary.md` said every executor checks containment, ownership, dirtiness and force, with three named exceptions.
`internal/fabricengine/destroy.go` has long run ref moves and index and worktree resets outside that gate,
and the host-side git steps added more such primitives: `moveOwnRef`, `resetIndexAndWorktree`, `removeMergeState`, `removeTentFile`, `writeDetachedHead`, `replaceIndex` and `pushOwnBranchLeased`.
The section now matches the code.

- The gate binds the deletion of a path or a branch: a worktree, a pair's directory, link or leftover, and a branch, locally or on a remote.
  The three exceptions stay as they were.
- Primitives that move a ref, reset an index or worktree, or write or remove a git dir's file run outside the gate.
  So do the prune of a worktree registration and the removal of a host stage directory.
  Each meets a guard of its own, named in its doc comment.
  The section lists the accepted guards: compare-and-swap from the read tip, a lease on the remote tip, a caller restricted to a ref lym owns,
  a worktree state the caller ensures, git's own refusal, no-follow access below a host-resolved git dir,
  the exclusively created index lock, a confined handle, and a lock the caller holds.

## Design decisions

- The section names the guards and leaves the list of primitives to their doc comments, so a new primitive does not make the pattern file stale.
- The one-line rule in `PATTERN.md` does not mention the gate, so it is unchanged.
- No code changes: the doc comments of the ungated primitives already state their guard.

## Merge danger

**Door:** two-way
**Blast radius:** docs
