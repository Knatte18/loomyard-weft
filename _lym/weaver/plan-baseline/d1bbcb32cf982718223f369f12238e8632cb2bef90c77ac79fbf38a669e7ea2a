# Card 2 — gitrepo-tree-stream

**Create:**
- `plan:internal/gitrepo#Repo.WriteWorktreeTar` -> `func (r *Repo) WriteWorktreeTar(w io.Writer) error`
- `plan:internal/gitrepo#Repo.ExcludePatterns` -> `func (r *Repo) ExcludePatterns() (info, global []string, err error)`
- `plan:internal/gitrepo#Repo.InitEmpty` -> `func (r *Repo) InitEmpty(excludes []string) error`
- `internal/gitrepo/treestream_integration_test.go`

**Edit:**
- `cmd/lym#gitrepoPinnedRunBoundMethods`
- `cmd/lym#checkedCallPinnedRawSites`

**Extends:**
- `internal/gitrepo/doc.go`

**Intent:**
D10 sends the worktree to the farm as one tar stream and rebuilds an empty repository there; this card adds both ends to `internal/gitrepo`, the one place a git call of the caller and of the runner goes (`PATTERN-gitrepo-client-boundary`).

`WriteWorktreeTar` lists the files with `git ls-files -z --cached --others --exclude-standard` through `r.runChecked`, so tracked files, uncommitted edits and untracked, non-ignored files all go, and ignored files do not.
It writes each as a tar entry under its repo-relative slash path: a regular file with its mode's executable bit, and a symlink as a symlink with its target.
A tracked file deleted in the worktree is listed by git but absent on disk, and is left out.
A listed path that is a directory, a gitlink of a submodule, is left out too.
It reads file contents itself, so the stream holds the worktree's bytes, never the index's.

`ExcludePatterns` returns the lines of the worktree's `info/exclude` in its common git directory, and those of the file `core.excludesFile` names when it is set and readable, with comment and blank lines dropped; an unset key or a missing file gives no global lines.
`InitEmpty` runs `git init` in `r`'s path through `r.runChecked` and writes the given patterns, one per line, to the new repository's `info/exclude`; it commits nothing, so the repository holds no object of the caller's.

`WriteWorktreeTar` and `InitEmpty` join `gitrepoPinnedRunBoundMethods`, since their bodies call `r.runChecked`.
`ExcludePatterns` reads `core.excludesFile` with `git config --get` through `r.run`, since an unset key exits 1 and `runChecked` would turn that into an error; it joins `gitrepoPinnedRunBoundMethods` too, and its `r.run(` line carries `//gitexec:raw`, so `checkedCallPinnedRawSites`'s `internal/gitrepo` count goes from 4 to 5 with its comment naming the new site.
No new `gitexec.Run` call appears in the package, so the two-call pin holds.
The methods are reached from a `main` package once later cards call them: `WriteWorktreeTar` and `ExcludePatterns` from the caller's farm attempt (card 11), `InitEmpty` from the farm server's run (card 7).

`treestream_integration_test.go` is tier1, in package `gitrepo_test`, and builds a repository with `gitkit` holding a committed file it then edits, a committed file it deletes, an untracked file, an ignored file, an executable file, a symlink and a gitlink entry added with `git update-index --add --cacheinfo 160000,<sha>,sub`, plus an `info/exclude` line and a `core.excludesFile` set to a test file.
It reads the stream back with `archive/tar` and checks the exact set of entry names, so the deleted file, the ignored file and the gitlink are absent, the edited file's new bytes, the executable bit and the symlink target.
It checks `ExcludePatterns` returns both sets, and in a second repository with `core.excludesFile` unset, the info lines and no global lines.
It checks that `InitEmpty` in a fresh directory leaves a repository with no `HEAD` commit whose `info/exclude` holds the patterns and whose `git status --porcelain` lists an untracked file but not a file a pattern names.

**ImpactSummary:** three new read-or-init methods on `gitrepo.Repo`, three entries in the run-bound method pin and one more raw site in the raw-git pin; no existing method changes.
