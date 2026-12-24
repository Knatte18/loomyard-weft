# Rewrite Go comments in internal packages to the writing rules

Rewrites comments and doc comments under `internal/` to the repository's writing rules,
as one part of a rewrite of the whole repository.
It covers a selection of packages, not the whole tree:
many of those from `actioncli` to `loggerconfig` in name order, the planning, version control and test support packages,
and several others further down the alphabet; test files are included.

No code changes, apart from the alignment `gofmt` redoes where comments changed
and lower recorded lengths in `cmd/lym/filelength_test.go` for files that got shorter.

The rewrite accepts some loss:

- Not every fact in the old comments is kept, and small errors in the new ones are accepted.
- A comment that the code already contradicted is left contradicting it.
- Many trailing comments, on struct fields and test steps among others, are moved or removed.

To check by hand: the new comments have not been read against the code.
Sample the ones that state a contract, such as package docs and exported doc comments,
for a dropped condition or a claim that became broader than the code.

## Merge danger

**Door:** two-way
**Blast radius:** comments
