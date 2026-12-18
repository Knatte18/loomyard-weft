# Count an extensionless card target for its parent directory

`planparser.CardPackages` lists the Go packages a set of plan cards touches.
It took each target's directory from the ref's spelling alone,
so a target naming a file with no extension, such as `lymnet/farmserve/testdata/dpkg/neve-status`, read as a directory.
Written as a self glyph, that directory also counted as naming Go source,
so the file itself was handed to `go test` as a package and the run failed.

`CardPackages` now checks the worktree: a target that exists on disk as a file counts for the directory above it and names no Go source.
That directory is then listed only when it holds a `.go` file, as for any other non-Go target.

## Design decisions

- The check reads the disk in `CardPackages` alone, which already reads the worktree for `.go` files.
  `CardTargetDirs` and the other ref mappers stay disk-free, so an extensionless ref still reads as a directory there.
- A target that does not exist on disk keeps its spelled directory, so an extensionless package directory the cards create is unaffected.

## Merge danger

**Door:** two-way
**Blast radius:** planparser
