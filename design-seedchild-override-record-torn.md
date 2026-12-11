# A torn Seed-Child override record leaves stale run settings

`seedchild-override-record-torn` · Task · bug, batten, config · starting · Worktree-Create

The Seed-Child row keeps two records of the local config overrides it wrote: which files it made and which keys it added to another writer's file (`internal/battenshed/seamchild.go`).
`writeRecord` (`seamchild.go:295-304`) writes them with a truncating `os.WriteFile`, and `readRecord` (`seamchild.go:279-292`) treats a record that is not valid JSON as empty with one Warn.

A kill mid-write leaves a torn record of the files the row made, which then reads as "made none".
The next pass finds the row's own override file and takes it for another writer's (`seamchild.go:206-215`):
the old keys win over the new run settings, and the file is never removed once the settings stop naming it, so the pair runs with stale settings for the rest of its life.

Fix in one line: write the records through `fsx.AtomicWriteBytes`.
