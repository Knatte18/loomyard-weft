# Pair removal mistakes a colleague branch ending in the slug for the pair own

`fabric-colleague-branch-slug` · Task · bug, fabric · draft

Depends on: [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md)

## Seen (F11 of `fabric-branch-and-handle`'s code review, 2026-12-03)

`SlugOfBranch` reads any branch through its last slash as the slug, to recognise pairs made under another machine's prefix.
So a checked-out colleague branch whose last segment equals the slug, such as `knut/<slug>`, reads as the pair's own:
the pair's removal hands that branch's origin delete over, kept only while unlanded,
and leaves the slug's real own branches behind.

## Idea

`inspectPair` in `internal/fabricengine/remove.go` treats the warp branch as the pair's own
only when `pairBranchNames(t.cfg, slug)` holds it or its records branch exists locally or on origin,
and otherwise takes the own-branch path.
