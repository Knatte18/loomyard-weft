# Let quarry move write under the worktree's .scratch link

`lym quarry move` refused a destination under `.scratch` with "path escapes from parent".
The verb opened both files through an `os.Root` on the worktree,
and `.scratch` is a link to a directory outside it.
A block to be taken out of the code therefore went through a throwaway file in a source package,
where it could be committed by mistake.

A destination at or below the `.scratch` link at the worktree's anchor is now opened through an `os.Root` of its own,
on the directory the link points to.
The help text of the verb and `docs/overview.md` say so.

Closes #559

## Design decisions

- Only the `.scratch` link is let through.
  Every other link out of the worktree is still refused, and so is a link inside `.scratch` that leads out of it.
- The source must still lie in the worktree: a block is not moved back out of `.scratch` with this verb.
- When `.scratch` is a plain directory or missing, the destination is handled as any other path in the worktree.
- Outside a hub, a `.scratch` link in the working directory is accepted the same way.
- `fabricengine.ScratchLinkPath` now takes the anchor's path instead of a `lymcwd.Location`,
  since there is no location outside a hub.

## To check by hand

- No test covers a worktree whose anchor is a subdirectory.
  There the destination is still relative to the worktree root, such as `<anchor>/.scratch/dropped.go`.

## Merge danger

**Door:** two-way
**Blast radius:** quarrycli
