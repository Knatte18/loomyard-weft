# Format every language's changed files before a row's verify gate

Before a run's verify gate judges the tree, lym now formats the source files the task branch changed and commits the rewrite.
It covers every language the language table holds, with formatters only, never linters or lint fixes.
No agent spends a turn on formatting, and no gate checks it.

## What changes

- **Formatter kinds.** `langtable` adds three formatter kinds beside `go-format`.
  - `ruff-format` (Python) runs `.venv/bin/ruff format`.
  - `node-package` (TypeScript) runs prettier, else `biome format`, whichever the worktree's `package.json` declares, from `node_modules`.
    A manifest that declares neither formats nothing.
  - `dotnet-whitespace` (C#) runs `dotnet format whitespace --folder`, which changes only whitespace.
  Each program comes from the worktree's own environment, or from PATH for `dotnet`; nothing is downloaded.
  The repository's own formatter config decides the style.
- **`internal/sourceformat`** (new) holds the `formatters` registry, keyed by kind, which moves here from `internal/loomcli`.
  `Format` rewrites named files and returns one note per language it skipped:
  a missing program, a declared formatter missing from `node_modules`, a failed run or a file that does not parse.
  Formatting never fails its caller.
  Each program runs from the worktree root inside the tenter that worktree code runs in, with a timeout.
- **The format step.** `sourceformat.Step` formats the files that differ between the merge base and HEAD on a clean worktree.
  It commits the rewritten files as `Format the changed source files` and records the tree before and after that commit in `formatted.json`.
  The record lives in the worktree's gate directory, beside `green.json`.
  The step logs each note.
- **Where it runs.** The shed recipe's `verify` gate entry wraps its gate in `loomshed.WithFormatStep`.
  The wrapper runs whenever the env carries a format step and a merge-base reader, which loom's wiring gives every run that records a parent branch.
  The step runs at each arrival before the gate's own clean-tree check, lints and verify command.
  So the row's gate and its commit history both hold the formatted tree.
  A step error is logged and the gate runs on.
- **Green carry.** `openGreen` in `internal/gatecli` reads the formatted-trees record.
  It gives the current tree a copy of each green entry of any tree that format steps alone turned into it.
  A tree that differs from a green tree only by formatting therefore runs no tier again.
  The copies are never marked as run on the tree, so Finalize's gate key, which stands only on a pass of its own tree, does not take them.
- **`lym loom fmt`** stays an on-demand verb for in-process kinds (Go).
  It reads its formatter from the shared registry and refuses a file whose kind runs a program.
- **Formatting checks removed.** The edit directive no longer tells agents to run `lym loom fmt`.
  `internal/testkit/gofmt_test.go`, the module-wide gofmt check, is deleted.

## Design decisions

- The step commits on its own: by the time a row's verify gate arrives, the writer has already committed, and the gate needs a clean tree.
  A dirty worktree formats nothing, so the step never takes in edits it did not make.
- An agent's own `lym gate test` calls, red-first runs on the base's code, overlay runs and temporary checkouts never format.
  The step lives only in the verify-gate wrapper, not in the gate command.
- The carry is worked out when the record is read, not by copying entries on write.
  The green record's pruning and the hub record stay as they were, and the carry follows any number of format steps back.
- The webster Master's verify gate and the landing gate do not run the step.
  The row's own verify gate already formats the branch, and a lym commit inside webster's run would trip its fix-commit checks.
- Python's `ruff` is taken from `.venv/bin` only, the path the Python preset's build makes.
  A hub whose environment lacks it gets a logged note, not a failure.
- The gofmt check is removed, not kept beside the step:
  the step formats every changed Go file before a row's gate, so the check could fail only an agent's own mid-work run, which the requirement rules out.
  Its commit carries a `Loosened-Check` line.

## Tests

- `internal/sourceformat`: tier0 tests cover `Format` (Go rewrite, unparseable Go, missing ruff, a manifest with no formatter, declared prettier missing, files no row holds) and the formatted-trees record (chains, an absent record, pruning).
  The registry has a coverage test.
  A tier1 test drives `Step.Run` over a real repository: the commit and its record, a formatted branch, and a dirty worktree.
- `internal/gatecli`: a `TestGreenRecord` case checks that a pass carries to the formatted tree and that an exact-tree lookup does not take it.
- The tests were compiled and vetted but not run here; the verify gate runs them.

## Merge danger

**Door:** two-way
**Blast radius:** gate
