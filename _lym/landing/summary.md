# Rewrite the comments of the shuttle and reed packages

Rewrites the comments and docstrings of `internal/shuttleengine`, `internal/shuttlecli`,
`internal/reedengine` and `internal/reedcli` to be shorter and plainer, as one part of a repository-wide rewrite.
`internal/shuttleengine/send.go` and the `testdata` directories are untouched.

No code behavior changes.
Apart from comments, the diff holds the realignment `gofmt` makes once trailing comments are gone,
and lower recorded lengths in `cmd/lym/filelength_test.go` for files that got shorter.

The rewrite does not keep every fact the old comments held.
The changed comments were not read against the code afterwards, and some comments that the code contradicts remain.

## Merge danger

**Door:** two-way
**Blast radius:** comments
