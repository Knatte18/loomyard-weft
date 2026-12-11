# Write the Seed-Child override records whole

The Seed-Child producer (`internal/battenshed/seamchild.go`) keeps two records in its scratch directory:
the modules whose local config override file it made, and the keys it added to files another writer made.
`writeRecord` wrote them with a truncating `os.WriteFile`.
A kill or a full disk mid-write left a torn record, and `readRecord` reads a record that is not valid JSON as naming nothing.
The next pass then took the producer's own override file for another writer's:
its old keys won over the current run settings,
and the file was never removed once the settings stopped naming its module.

`writeRecord` now writes through `fsx.AtomicWriteBytes`, which writes a temp file in the same directory and renames it over the record.
A failed or killed write leaves the earlier record in place.
`fsx.AtomicWriteBytes` creates the directory itself, so the separate `MkdirAll` is gone.
`fsx` joins the package's import allowlist in `seam_enforcement_test.go`.

## Tests

`TestSeedChild_AFailedRecordWriteKeepsTheFilesItMadeItsOwn` (`seamchild_linux_test.go`) runs a first Call that makes a `loom` override.
It then rewrites the record of made overrides in a child of the test binary under a 4-byte file size limit, so the write fails part-way.
A second Call, whose settings no longer name `loom`, must remove the file.
With the old `writeRecord`, the torn record would read as naming nothing, so the second Call would keep the file as another writer's.
The test has not been run against the old `writeRecord`.

The test uses `internal/testkit/fsizekit`, so the package's `TestMain` now hands a child process to `fsizekit.ServeChild` first.
The new file is added to the hermetic-environment allowlist in `cmd/lym/hermeticenv_test.go`, since it starts its own test binary.

## Check by hand

- `fsx.AtomicWriteBytes` does not call `fsync`.
  The records are now safe against a kill or a full disk, not against a power loss.
- A kill after the temp file is created leaves a stray `.tmp-*` file in the scratch directory.
  Nothing reads it, and nothing removes it.
- A rewritten record now has mode `0600`, the mode `os.CreateTemp` gives, where `os.WriteFile` gave `0644`.
  Only the producer reads the records, so this should not matter.

## Merge danger

**Door:** two-way
**Blast radius:** batten
