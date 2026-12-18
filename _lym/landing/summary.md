# Leave a path a later card removed out of the card-scoped test packages

When `--card` names several cards together, one card may write a path that a card numbered after it deletes,
moves away or removes as a Rename's old side.
Once the path is gone from disk, `CardPackages` could still list `./<path>`, which then reached `go test`.
This happened for a removed file with no extension and for a removed Go directory.

`CardPackages` now drops a target directory when both of these hold, whatever the cards write to it:

- it is missing from the worktree;
- a card numbered after the one targeting it removes it, a file in it, a directory holding it,
  or a directory or package directly under it.

Removing a member never counts, since it takes away code and not a directory.

The disk check is what decides whether the removal has happened:
a path that a later card will remove stays listed while it is still on disk.
The order between cards is their card numbers.

`CardPackages`' doc comment and the `--card` description in `internal/gatecli/doc.go` state the rule.
`TestCardPackages` covers both removed shapes and a directory still on disk.

## Merge danger

**Door:** two-way
**Blast radius:** planparser
