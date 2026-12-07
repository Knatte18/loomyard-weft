# Name a missing farm toolchain and the build command that makes it

A Python hub whose anchor worktree had no `.venv` paired with its farm without a word.
The listener read no Python toolchain there, so it provisioned the farm with none, and every tier run would have stayed on the hub's machine.
The only trace was a warning in the listener's log, and the command that makes the `.venv` was in the docs alone.

## What changes

- **`lym gate farm pair`** reads this machine's toolchain of the hub's farm language in the anchor worktree once the listener is started.
  When the read fails, it prints a line saying the farm is provisioned with none, so the hub's tier runs stay on this machine.
  The line names the failed read, the way forward and that the listener then drains, so the next gate call provisions it.
  The JSON envelope carries the same text as `toolchain_unread`, empty when the read succeeds.
- **Way forward per toolchain kind.**
  The hub-side toolchain kinds in `internal/farmlisten` now own a `wayForward(worktree, build)` in place of the fixed anchor-only text.
  For a uv-managed CPython it names the worktree's `.venv` and the hub's `gate.build` command that makes it,
  or `uv venv` when the hub declares no build step.
  Go and .NET name their program on `PATH`; .NET names the worktree's `global.json` SDK; node-dist names an official tarball, nvm or fnm.
  `farmlisten.UnreadToolchainCause` composes the failed read and that way forward, and is the one place that does.
- **A gate call** whose worktree resolves no toolchain of the hub's farm language now stays local with that same cause.
  `farmBar` checks this before the dependency check and reports the cause as printed whatever `beam.gate_host` says.
  Before, it printed nothing on an `auto` call, and the cause named no build command.
- **The listener's anchor cause** (`State.ToolchainCause`, for a worktree whose toolchain the listener does not provision because it read none in the anchor) now names the build command too.
  It takes the hub's build command as a new argument.
  The listener's log warnings for an unread own or extra toolchain log the composed cause.

## Design decisions

- A toolchain read's error now states the cause alone.
  The way-forward clause moved out of `uvInstallOf`'s error and out of the node-dist errors, so the composed cause names a way forward once rather than twice.
  The node-dist test no longer asserts that `NodeDistRoot`'s error names an official Node tarball.
  `TestUnreadToolchainCause` asserts that way forward instead, as an exact string.
- Pair reads the toolchain itself rather than the listener's state record.
  A live listener on the same address and token is not restarted, so its record can predate a `.venv` made since.
- Pair covers the hub's own farm language only.
  An extra language in `gate.farm.toolchains` that cannot be read still only logs a warning, which now holds the composed cause.
  The listener does not drain when an extra becomes readable, so a pair line could not promise a re-provision for it.
- `farmBar` now reads the worktree's toolchain at placement on every hub with the farm on, once per call, as it is cached.
  On a Go hub that is one `go env` the farm attempt ran anyway.

## Tests

- `TestUnreadToolchainCause` (farmlisten) pins the exact cause for each toolchain kind, the Python rows with and without a build command.
- `TestToolchainCause`'s unread-anchor row now also asserts the build command in the way forward.
- `TestFarmBar_AnUnreadableToolchainStaysLocalNamingTheBuildStep` pins the bar's exact text and that it is printed whatever the host.
- Pair's new line has no test of its own: it is `CallerToolchain` plus `UnreadToolchainCause`, and a pair test that fails that read would need a hub whose toolchain is unreadable.

## Merge danger

**Door:** two-way
**Blast radius:** farm
