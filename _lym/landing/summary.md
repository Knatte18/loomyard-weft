# Say why a farm gets no toolchain, and how to make one

`lym gate farm pair` succeeded on a Python hub whose anchor worktree had no `.venv`.
The farm listener then read no Python toolchain, and nothing at pairing said that tier runs would stay local.
Pairing and gate calls now name the unread toolchain and the way forward.

- `lym gate farm pair` still succeeds, and adds a line when it cannot read the hub's farm-language toolchain
  in the anchor worktree.
  Its JSON result gains `toolchain_unread`, which is empty when there is nothing to report.
- A gate call whose worktree toolchain cannot be read keeps the run local and prints why,
  on an `auto` call as on a `farm` one.
- The farm listener's warnings, and the cause for an anchor toolchain the listener could not read,
  carry the same kind of way forward.
- For Python the way forward is `uv python install`, then the hub's `gate.build` command, or `uv venv` when it has none.
- `docs/gate-farm.md` and `docs/python-hub.md` describe this.

## Design decisions

- `farmlisten.UnreadToolchainCause` words the failed read, and each toolchain kind supplies its own way forward.
  The node read errors therefore no longer embed one.
- `uv python install` comes first because uv falls back to a system Python while it manages none,
  so re-running the build step alone could remake the same unusable `.venv`.
- `buildCommandLine` renders the build step as a POSIX shell line.
  When the step has env, or its directory differs from the one the user is told to run the line in,
  the command is wrapped in a subshell.
  The directory and env then reach every part of a compound command and do not stay in the user's shell.
  A step with no directory of its own runs in the anchor directory.
- A cancelled call's failed toolchain read is not reported as an unread toolchain.

## To check by hand

- The Python way forward for a `.venv` made from a system CPython
  (`uvPythonToolchain.wayForward` in `internal/farmlisten/language.go`):
  confirm that `uv python install` followed by the build command yields a uv-managed `.venv`.
  Following it was not tried.
- `buildCommandLine` in `internal/gatecli/build.go`: no test pins the forms with a directory or env.
  The line is not shaped for Windows, where the build step runs under `cmd`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
