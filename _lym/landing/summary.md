# Format every language's changed files where a row ends

lym now formats the source files a branch changed in every language it ships, with no agent turn.
Until now only Go had a formatter, which an agent ran by hand with `lym loom fmt`,
and `internal/testkit/gofmt_test.go` failed any unformatted Go file at the tier0 gate.
The new step runs formatters only, never linters or lint fixes:
a formatter keeps the code's behaviour, while a lint fix such as import sorting can change it.

## What changes

- **Formatter kinds.** `langtable.FormatterKind` gains `ruff-format` (Python), `node-package` (TypeScript) and `dotnet-whitespace` (C#),
  and `languages.yaml` names them on those rows.
  - `ruff-format` runs `ruff format` from the worktree's `.venv`.
  - `node-package` runs prettier, else `biome format`, whichever `package.json` declares in `dependencies` or `devDependencies`, from `node_modules`;
    a manifest that declares neither, or no manifest, formats nothing.
  - `dotnet-whitespace` runs `dotnet format whitespace --folder --include <files>` from PATH, never `style` or `analyzers`.
  - Go stays in-process with `go/format`; `goimports` is never run.
  The registry moves from `internal/loomcli` to the new `internal/sourceformat` package.
  The repository's own config (`pyproject.toml`, `.prettierrc` and the like) decides the style, and nothing is downloaded.
- **The format step** (`sourceformat.Step`) formats the files that differ between the merge base and HEAD and commits the rewrite as `Format the changed source files`.
  It runs only on a clean worktree, runs each program inside the worktree's tenter with a five-minute timeout, and leaves Go files under `testdata` alone.
  A missing tool skips its language, and an unparsable Go file is left as it is, each with a note.
  A program that fails also gets a note, and the rewrites it made before failing are committed.
  A rewrite the step cannot commit is written back to its original bytes and unstaged.
  The step's own failures never fail a row or a gate.
  A gate arrival still fails when the merge base read fails, and the gate's clean-tree check fails a tree the step left dirty.
- **Where it runs.** `shedrecipe` wraps every `verify` gate with `loomshed.WithFormatStep`, so each arrival formats before the gate runs,
  and wraps the `Implementer` and `SamplerSession` build rows with `loomshed.WithFormatStepOnDone`, so the rows after them read the formatted tree.
  The step's notes go to the run's parent through `Env.NotifyParent`; a line that repeats the last one posted is not posted again.
  An agent's own `lym gate test` calls, red-first, overlay calls and temp checkouts do not format, so no file changes under an agent mid-work.
- **Green carry.** The step appends each formatting commit's before and after trees to `formatted.json` in the worktree's gate directory, keeping the last 50 pairs.
  `openGreen` in `internal/gatecli/green.go` copies every green entry of a tree that formatting alone turned into the current tree, over any number of steps,
  so a tree that differs from a green tree only by formatting runs no tier again.
  A copy keeps the `ran_on_tree` of the entry it copies,
  so Finalize's gate key takes a pass that ran on the earlier tree, and still takes no inert carry.
- **Removed.** `TestGofmt_ModuleFilesAreFormatted` is deleted, since the gate no longer checks formatting.
  The edit directive stencils for Claude and Codex no longer tell an agent to run `lym loom fmt`;
  the verb stays for formatting a named Go file on demand.
- Docs (`docs/languages.md`, `docs/overview.md`, `docs/dotnet-hub.md`, `pattern/PATTERN-language-table.md`, `contracts/specs/implementer-spec.md`) describe the step, the new kinds and the carry.

## Design decisions

- The step commits its own rewrite rather than leaving it dirty, so the gate's clean-tree check passes and the carry can key on trees.
- The carry trusts a formatter to keep behaviour.
  Bound, stated in `internal/gatecli/doc.go`: a test that reads source text, such as a line cap, is not rerun when only formatting changed that text.
- Nothing checks formatting any more: a file the step could not format, for a missing tool or a parse failure, lands as written, and only the parent's note says so.

## To check by hand

- The removal of `TestGofmt_ModuleFilesAreFormatted` (`internal/testkit/gofmt_test.go`) carries a `Loosened-Check` trailer whose cause is reasoned, not measured:
  the format step rewrites every changed Go file before a row's verify gate, so the check could only fail an agent's own mid-work gate call.
  Confirm that is acceptable for the loss of the module-wide gofmt check.
- Finalize's exact-tree lookup now takes a pass carried over formatting commits (`formattedCarries` in `internal/gatecli/green.go`).
  Confirm that a landing gate standing on a pass of the pre-format tree is acceptable, and that `green_test.go` covers both the carried pass and the inert carry it must still refuse.
- No end-to-end run against a real Python, TypeScript or C# worktree was made.
  The tests cover an absent program and a shell-script stand-in for `ruff`, never a real formatter.
  Run the step on a worktree that has `.venv/bin/ruff`, `node_modules/.bin/prettier` or `biome`, and `dotnet` to confirm each program's arguments and that it rewrites only the named files.

## Merge danger

**Door:** two-way
**Blast radius:** loom
