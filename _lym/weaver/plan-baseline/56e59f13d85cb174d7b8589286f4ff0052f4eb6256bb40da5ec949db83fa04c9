# Card 8 — tree-entries

**Create:**
- `internal/gitrepo#TreeEntry`
- `internal/gitrepo#TreeEntryKind`
- `internal/gitrepo#TreeEntryFile`
- `internal/gitrepo#TreeEntryExecutable`
- `internal/gitrepo#TreeEntrySymlink`
- `internal/gitrepo#TreeEntrySubmodule`
- `internal/gitrepo#Repo.TreeEntriesUnderDirAtRevision`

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
