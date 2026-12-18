# Count an extensionless file target for its parent directory

A card target that is a file with no extension, such as `testdata/dpkg/neve-status`, was read as a directory.
Its own path then reached `go test` as a package, which failed the card's verify run.
Such a target now counts for the directory above it and does not name Go source.
This also applies to the batch estimate and footprint in `internal/batcher`
and to the `verify-package-missing` check in `internal/planparser`.

## Design

- Only the disk tells an extensionless file from a directory, so `CardTargetDirs` takes an `isFile` function.
  `SizeSource` gains a matching `IsFile` method, which the calibration tool in `tools/tokencount` answers from the commit's tree.
- A member glyph or handle names a package, so it keeps its directory even when a file sits at that path.
- A path that is not yet on disk, or no longer is, still reads as a directory.

## To check

- Known gap, not fixed here and present before this change:
  `CardPackages` in `internal/planparser/targetdirs.go` still lists `./<file>` for an extensionless file
  that one card in the given set writes and a later card in that set deletes or renames away.
  The file is gone when the disk is checked.

## Merge danger

**Door:** two-way
**Blast radius:** planparser
