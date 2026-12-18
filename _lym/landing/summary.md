# Skip git's ref lock files in go-git ref listings

Listing a repository's branches or tags through gitrepo's go-git reads failed with `ref file is empty` whenever another git process was updating a loose ref at that moment.
A teardown that listed the branches of a weft repository halted on it, and a run moments later found no empty file under `.git/refs`.

git updates a loose ref by creating `<ref>.lock`, writing the new value into it and renaming it over the ref.
go-git's loose-ref walk reads every file under `refs/` as a ref, lock files included:
on a lock file still empty it fails the whole listing with `ErrEmptyRefFile`,
and on one already written it lists a branch named `<ref>.lock`.

The go-git handle's filesystem in `internal/gitrepo/gogit.go` now drops every file ending in `.lock` from its listings of `refs/` and the directories under it, as `git for-each-ref` does.
No valid ref name ends in `.lock`, so no real ref is hidden.
The fix covers every go-git read that walks the refs, `BranchRefs`, `TagRefs` and the branch and tag tips of the blob reads alike.

## Design decisions

- The fix hides the lock files rather than retrying the read on an empty one.
  A retry would still list a written lock file as a branch, would hold the object store's read lock while it waited,
  and would fail for good on a lock file a crashed git process left behind, which git itself ignores.
- `TestReportReads`'s BranchRefs step gains two lock files, one empty and one holding a commit, and still expects only the real branches.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
