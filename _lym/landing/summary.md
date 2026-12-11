# Probe write grants beneath guarded directories

Before a session launches under tenter, a write probe runs inside the tent and refuses the launch when the session could write a path lym runs or trusts outside every tent.
That set includes the Claude plugin tree, the repositories' git hooks, lym's install directory and Bolt's config directories.
Until now the probe tested a guarded directory at its own path only.
A policy that granted write on one plugin's install directory, or on `hooks/pre-commit`, went undetected.

## What changes

- `internal/tenting`'s `probeScript` now counts a guarded directory as writable when it or any directory or regular file at any depth beneath it can be written.
  Directories are tested by making a file in them and regular files by opening them for append, the same tests the script runs on a guarded path itself.
  The walk follows no link, and a directory beneath that the shell cannot list hides what lies under it.
  A missing guarded path is not walked, so the walk never covers its nearest existing parent.
- The walk keeps forks rare.
  `find` picks out by mode the entries the user owns whose mode denies the write, and only those take the existing chmod-and-retry path, which forks `ls` and `chmod`.
  Every other entry costs one open, done by the shell itself.
  The per-path open no longer runs in a subshell: it opens through `true`, a regular builtin, inside a brace group.
  A failed redirect on `true` does not end a POSIX shell, while one on the special builtin `:` does, which is why the old code needed the subshell.
- The launch refusal in `internal/shuttleengine` now says a file or directory beneath a named path counts, so the operator knows where to look for the grant.
- The docs that stated the gap now describe the walk: the `Check` and `probeScript` docs, the `internal/shuttleengine` package doc, and the outcome of `docs/research/llm-code-run-unconfined.md` with its `docs/research/README.md` entry.

## Cost against the check's timeout

The probe shares the check's 30 s timeout with tenter's start.
The walk was timed on a copy of a real Claude account's plugin tree: 8,841 entries, 1,159 of them directories.
In the timed script, every write was made to fail without writing anything, as under a tent that denies the whole tree:

| Tree | Walk time |
|---|---|
| Plugin tree, modes as installed (9 entries deny their owner the write) | 0.41 to 0.72 s over five runs |
| Same tree with every entry made read-only | 124 and 145 s over two runs |

The second row is a worst case, not a real tree.
The check would then time out, and a timed-out check fails the launch rather than starting it unconfined.

## Design decisions

- The probe reports the guarded path, not the entry beneath it that it found writable.
  That keeps the contract `Check.Writable` gives its callers, a subset of the paths they passed in.
  The refusal names the guarded directory and says that a path beneath it counts.
- The walk stops at the first writable entry it finds.
- The test cannot reach the walk with ordinary permissions, because outside a tent a non-root user can always write a directory they own by changing its mode.
  So it uses a directory whose path is too long under `PATH_MAX` for the probe's file name, holding a short-named file.
  Only that file, found by the walk, makes the directory count.
  `/etc` remains the case where the walk runs and finds nothing.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
