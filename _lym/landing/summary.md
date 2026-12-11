# Probe write grants beneath guarded directories

Before a session launches under tenter, a write probe runs inside the tent and refuses the launch when the session could write a path that is run or trusted outside every tent.
Those paths include the Claude plugin tree, the repositories' git hooks, the install directory and Bolt's config directories.
The probe tested a guarded directory at its own path only,
so a policy that granted write on one plugin's install directory, or on `hooks/pre-commit`, went undetected.

## What changes

- `probeScript` in `internal/tenting` now also counts a guarded directory as writable when any directory or regular file at any depth beneath it can be written.
  It tests each as it tests a guarded path itself: by making a file in a directory, and by opening a file for append.
  The walk follows no link, and what lies under a directory it cannot list is not judged.
  A missing guarded path is not walked.
- A probe with paths to judge now fails the check when `find` or `id` cannot run.
- `find` picks out the entries the user owns whose mode denies the write, and only those take the chmod-and-retry path, which starts new processes.
  Every other entry costs one open in the shell.
  To get there, an open is no longer wrapped in a subshell: it redirects `true` inside a brace group,
  since a failed redirect on the special builtin `:` would end the shell.
- The launch refusal in `internal/shuttleengine` now says that a file or directory beneath a named path counts.
- The `Check` and `probeScript` docs, the `internal/shuttleengine` package doc, `docs/research/llm-code-run-unconfined.md` and its `docs/research/README.md` entry describe the walk where they described the gap.
- The `Check` and `probeScript` docs now say that a check killed during a mode test can leave an owner bit added.

## Design decisions

- The probe reports the guarded path, not the writable entry beneath it, so `Check.Writable` stays a subset of the paths passed in.
- Each batch of the walk stops at its first writable entry, while `find` still walks the rest of the tree.
- To make only the walk find a write outside a tent, the test uses directories whose paths are too long under `PATH_MAX` for the probe's file name, each holding a short-named file.
  One file is writable as it is and the other only after a mode change.
  These cases run on Linux alone, since such paths cannot be built on macOS.

## Cost against the check's timeout

The probe shares the check's 30 s timeout with tenter's start.
On a copy of a Claude account's plugin tree of 8,841 entries, timed outside tenter with every write made to fail, the walk took 0.14 to 0.17 s.
A tree where many entries the user owns deny the write by mode costs more, since each takes the chmod-and-retry path.
Check that cost against the timeout, as the docs give no figure for it; a check that times out fails the launch.

## To check by hand

- **The walk's mode-change route** (`internal/tenting/probe_test.go`): its coverage is the deep read-only file in `TestConfinement_CheckProbesWrites`, on Linux alone.
  Check that this row is enough; on macOS no case reaches the walk's writable result.
- **A walk that fails open** (`probeScript` in `internal/tenting/tenting.go`): the script checks up front that `find` and `id` run, and no test covers that refusal.
  A failure later in the walk is not detected, since `beneath` discards errors and reads empty output as nothing writable.
- **The timing's set-up** (`docs/research/llm-code-run-unconfined.md` and `docs/research/README.md`): both say the walk was timed outside tenter on a copy, with every write made to fail.
  Neither says how the writes were made to fail or on what machine, so the figure cannot be reproduced from them.
  The walk was not timed inside tenter.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
