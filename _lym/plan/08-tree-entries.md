# Card 8 — tree-entries

**Create:**
- `plan:internal/gitrepo#TreeEntry` -> `type TreeEntry struct`
- `plan:internal/gitrepo#TreeEntryKind` -> `type TreeEntryKind string`
- `plan:internal/gitrepo#TreeEntryFile` -> `const TreeEntryFile TreeEntryKind = "file"`
- `plan:internal/gitrepo#TreeEntryExecutable` -> `const TreeEntryExecutable TreeEntryKind = "executable"`
- `plan:internal/gitrepo#TreeEntrySymlink` -> `const TreeEntrySymlink TreeEntryKind = "symlink"`
- `plan:internal/gitrepo#TreeEntrySubmodule` -> `const TreeEntrySubmodule TreeEntryKind = "submodule"`
- `plan:internal/gitrepo#Repo.TreeEntriesUnderDirAtRevision` -> `func (r *Repo) TreeEntriesUnderDirAtRevision(rev, dir string) ([]TreeEntry, error)`

**Edit:**
- `internal/gitrepo_test#TestHistoryReads`

**Uses:**
- `internal/gitrepo#Repo.FilesUnderDirAtRevision`
- `internal/gitrepo#Repo.WriteTreeAtRevision`
- `internal/gitrepo/doc.go`

**Intent:** D6's extract writes regular files only and lists the symlink and submodule entries of a tag tree as skipped, so it needs every entry of a subtree with its kind; `FilesUnderDirAtRevision` returns regular files alone and `WriteTreeAtRevision` drops the others silently.

- `TreeEntry` holds `Path string` (slash path relative to dir) and `Kind TreeEntryKind`, one of the constants `TreeEntryFile`, `TreeEntryExecutable`, `TreeEntrySymlink` and `TreeEntrySubmodule`, declared with it.
- `TreeEntriesUnderDirAtRevision` walks dir's whole subtree in rev's tree, as `FilesUnderDirAtRevision` does through `dirTreeAtRevision`, including submodule (gitlink) entries, which `tree.Files()` skips, so the walk goes over tree entries. Results are sorted by path. An absent directory is an empty result, and an invalid rev returns `ErrInvalidSHA`.

Test: `TestHistoryReads` (tier 1) gains a step that commits a symlink beside a file and an executable under a directory, and asserts `TreeEntriesUnderDirAtRevision` lists each with its kind, and an absent directory lists none.

**ImpactSummary:** One new read method on `gitrepo.Repo` and one step in its existing history-reads test; no existing method changes.

**Commit:** 8: List a tree's entries with their kinds
