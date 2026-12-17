# Refuse _lym and .lym at a worktree root that is not the anchor

`_lym` and `.lym` belong under the anchor alone.
In a hub whose anchor is a subdirectory, a session working from the repository root could write and commit
`<root>/_lym/landing/summary.md` instead of the file under the anchor.
Two guards now stop this, and both do nothing when the anchor is the worktree root.

## Shell guard

A new `shellguard` row, `lym-dir-outside-anchor`, refuses a shell write, create or move into `<root>/_lym`
or `<root>/.lym`, and names the same path under the anchor as the way forward.
It applies to Claude and Codex sessions, with no config key.
Removing such a path, or moving it out, is allowed.

`shuttleengine.NewRunner` fills the new `Config.StrayLymDirs` from the anchor and worktree root it is told.
The caller supplies the directory names, so `shellguard` keeps its closed import set.
`shellguard.Rows` takes the value as a new argument, and the zero value adds no row.

The row is a guardrail that reads static command text.
It matches only a redirect, `tee`, `mkdir`, `touch`, `truncate`, `cp`, `mv`, `git mv`, `ln`, `install`, `rsync`
and `dd of=`.
A write by any other command passes, such as `curl -o`, `tar -C` or `sort -o` into those directories.
A relative path, a path spelled through a variable, a write from a script file, `eval` or `find -exec`,
a copy into the root itself that creates the directory, and a destination followed by another word all pass.
A root or anchor path holding a quote or a backslash leaves the row out with a warning.

## Landing halt

`Finalize` halts when the change adds a path under `<root>/_lym` or `<root>/.lym`:
the task head's tree holds it and the branch point's tree does not.
What the worktree holds does not matter.
The way forward is to `git rm` the path, commit, and run `lym loom resume`.
The new `Deps.PathsAt` seam, backed by `fabricengine.Fabric.PathsAt`, answers which paths a commit holds.

The halt is the commit guard for writes the shell guard cannot see.
It covers every commit route at the point of landing.
No commit-time refusal is added beside `fabriccore.CommitGuard`, so such a commit can exist on the task branch until then.
The halt is tested in `internal/landingshed/autorun_test.go`.

## To check by hand

- Imports, `internal/shellguard/straylymdirs.go`: the package must not import `internal/lymdirs`,
  which is outside the set `PATTERN-leaf-packages` allows it; the directory names come in through `StrayLymDirs.DirNames`.
- Halt input, `strayLymStop` in `internal/landingshed/straylymdirs.go`: it must judge from the two commits' trees,
  not from which files exist in the worktree.
- Commit refusal, the same function: a commit adding such a path is stopped at landing, not when it is made.
  Check that this is enough.
- The comment on `strayLymDirsPattern` lists the reads the row falsely denies, but omits
  `touch -r <root>/_lym/x f`, which by the pattern is denied too.
- Case variants such as `_LYM` pass the landing halt, also on a filesystem that ignores case.

## Merge danger

**Door:** two-way
**Blast radius:** hub
