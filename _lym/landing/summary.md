# Refuse a worktree with no anchor record on a subdirectory-anchored hub

Closes #511

On a hub whose anchor is a subdirectory, a new worktree exists on disk for a moment before its records sibling holds `.lym-anchor`.
A process that resolved a location in that moment, such as a pusher, got the worktree root as its anchor and wrote `.lym/` there,
so the next clean-tree check refused the worktree until someone deleted the stray directory by hand.

`lymcwd`'s path resolvers (`Resolve`, `ResolveWorktree`, `ResolveWithin`, `ResolveInside`) now refuse such a worktree with the new `ErrAnchorNotRecorded`.
They refuse when the worktree records no anchor and the hub's prime records one below its root.
The error names the missing marker, the prime's anchor and the way forward:
run the command again once the worktree is made, or write and commit the marker for a worktree that lacks one for good.
Every lym file a caller would place through the refused location is never written, so the root stays clean.

## Design decisions

- The check keys on the prime's own marker: the prime's name is the hub name without its suffix, which `lymcwd` already derives.
  A hub mid-clone, whose prime records nothing yet, a prime resolving itself, and a repository that is no hub keep the `"."` fallback.
- `NamedWorktree` keeps the `"."` fallback.
  Worktree creation calls it for a worktree whose marker is not written yet, as when an adopted branch gets its anchor derived.
  Refusing there would break pair creation on subdirectory-anchored hubs.
- The order of worktree creation is unchanged:
  the code worktree is still checked out before the records worktree that carries the marker.
  With the refusal, a location resolved in that window fails instead of pointing at the root, so the window no longer misplaces files.
  Writing the marker first would reorder creation and its rollback.
- No guard was added to the pre-push notice writer.
  The location it is handed can no longer point at the root of such a worktree.
- A hub-wide scan that resolves every worktree, such as the code-worktree listing, can now fail during the short creation window of another worktree on a subdirectory-anchored hub.
  Before, it returned that worktree with a wrong anchor.

## Check by hand

- On a hub anchored at a subdirectory, create a pair and confirm no `.lym/` appears at the new worktree's root and Preflight passes.

## Merge danger

**Door:** two-way
**Blast radius:** cwd
