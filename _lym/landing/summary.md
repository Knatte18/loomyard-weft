# gitrepo: skip git's ref lock files when listing refs

A ref listing through `internal/gitrepo` failed with `gitrepo: list branches: ref file is empty` while another git process was updating a ref.
It halted a remote teardown at the archive of its records;
a repeat run succeeded, since no empty file remained by then.

## Cause

git updates a ref by creating `<ref>.lock`, writing the new value into it and renaming it over the ref.
The lock file is empty for a moment.
go-git reads every file under `refs/` as a ref, lock files included, and fails the whole listing on an empty one.

## Change

The go-git handle's storage now wraps the git directory's filesystem in `refsWithoutLockFiles` (`internal/gitrepo/gogit.go`).
Its `ReadDir` drops every non-directory entry whose name ends in `.lock` from `refs` and the directories under it.
Other paths pass through unchanged.
git's own listing skips lock files the same way, and no valid ref name ends in `.lock`.

A lock file that holds a value is skipped too: it is a value not yet in effect, so the listing returns the ref's current value.

The fix is a filter, not a retry or a `git for-each-ref` call, so a listing stays in-process and never waits.
Reads of a ref by name are unaffected.
`internal/gitrepo/doc.go` records the go-git behaviour among its pitfalls.

## Tests

`TestReportReads` in `internal/gitrepo/reportreads_integration_test.go` plants two lock files under `refs/heads`:
an empty one, as caught before the write, and one holding a commit hash, as caught before the rename.
`BranchRefs` must list only the real branches.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
