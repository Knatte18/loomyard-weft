# Rewrite the comments of the fabric and shed packages

Rewrites the comments and docstrings of the `fabric*` and shed packages to the repository's writing rules,
as one part of rewriting the comments of the whole repository.
The packages are `internal/fabricengine`, `internal/fabriccore`, `internal/fabriccli`, `internal/fabriclayout`,
`internal/shedadapters`, `internal/loomshed`, `internal/battenshed`, `internal/shedrecipe`, `internal/shedverbs`
and `internal/shedengine`.

No behaviour changes.
In the Go code of these packages, the only edits outside whole comment lines are `gofmt` realignment
and the removal of trailing comments.
`cmd/lym/filelength_test.go` records lower lengths for the files it already listed that got shorter.

The rewrite does not try to keep every fact.
Several package docs are much shorter, most visibly in `internal/fabriccore`, `internal/battenshed`
and `internal/shedverbs`.
The changed comments were not read against the code afterwards, and some comments the code contradicts remain.

## Merge danger

**Door:** two-way
**Blast radius:** comments
