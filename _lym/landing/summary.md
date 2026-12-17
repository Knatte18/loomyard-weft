# Drift: the hub reconcile removes a retired {skip_file} argument

A hub whose `drift.capture` or `drift.compare` command still handed over the retired `{skip_file}` placeholder was refused at every drift run.
The third sandbox trial (`docs/research/area-trial-sandboxes-round-3.md`) hit it on the C# hub, whose commands held `--skip-file {skip_file}`.
The only repair was a hand-written hub-wide config write from the prime.
The drift migration that once removed such arguments was deleted with the other one-off migrations, so no reconcile carried a hub across the change any more.

## What changes

- **`internal/driftengine/reinterpret.go`** adds `DropSkipFileArguments` and its ID `drift-skip-file-retired`.
  It removes from both commands each whole argument that hands the placeholder over:
  a variable (`-e NAME={skip_file}`, `--env NAME=…`, `--env=NAME=…`)
  or a long option's value (`--skip-file {skip_file}`, `--skip-file={skip_file}`), quoted or not.
  The command then runs as it ran with an empty skip file.
  Any other use of the placeholder, a positional one or an argument that ends a quoted `sh -c '…'` string, is flagged with its way forward and left in the command.
  It returns one line per command rewritten and one per command flagged.
- **`internal/configreg`** registers it on the drift module, so the hub walk applies it once per hub behind its board marker and mails the hub's orch what it rewrote or flagged.
- The run-time refusal of a command still holding `{skip_file}` is unchanged, so a flagged command keeps stopping a run at Preflight with its way forward.
- The `driftengine` package doc and the trial report's preamble and index entry name the repair.

## Design decisions

- A long option directly followed by the placeholder is taken as that option's value and removed with it.
  Drift no longer writes a skip file, so dropping the option is what an empty skip file meant.
  A boolean flag followed by a positional `{skip_file}` would also be removed; no known hub command has that shape.
- The rewrite reads only the hub base file: drift's commands are executable keys, closed to every local and worktree layer.

## Tests

- `TestDropSkipFileArguments` (`internal/driftengine`) drives the rewrite over the trial's command in both steps, the equals-sign, quoted, variable, side-by-side and backslash-continued forms, a positional use, an argument ending a shell string, a command both rewritten and flagged, and a file with no placeholder.
- `TestModules_DriftRegistersSkipFileRetiredReinterpretation` (`internal/configreg`) pins the drift row's registration, which no walk test reads.

## Merge danger

**Door:** one-way
**Blast radius:** drift
