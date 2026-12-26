# Let `lym quarry move` write under the worktree's `.scratch` link

`lym quarry move` refused a destination under `.scratch` with "path escapes from parent",
because the link's target lies outside the worktree and every destination was opened through an `os.Root` on it.
Taking a block out of the code therefore meant moving it into a throwaway file inside a package,
where it could be committed by mistake.
A destination under the worktree's `.scratch` link is now accepted.

Closes #559

## Design

- A destination at or below `.scratch`, when `.scratch` is a link, is opened through an `os.Root` on the link,
  so it stays confined to the link's target.
  Every other destination, and every source, stays confined to the repository.
- The destination is named from the repository root, also when the worktree is anchored in a subdirectory,
  as in `sub/.scratch/x.go`.
- An error from reading or writing a destination that is another file than the source now starts with
  `destination <path>:`,
  and the refusal of a destination that is a link to a missing file names its full path.
- `fabricengine.ScratchLinkPath` now takes the anchor path instead of a `lymcwd.Location`,
  so that `quarrycli` can also use it in standalone mode, where there is no location.

## Merge danger

**Door:** two-way
**Blast radius:** quarry
