# Automatic formatting and linting for every language

`language-format-lint` · Task · feature, gate, loom, stencil

## What the operator wants

Every language lym supports gets automatic formatting and linting, as Go has formatting today.
A hub writing Python, such as one on a machine where the operator writes Python with ruff, gets its files formatted and linted
without the hub's own gate config doing it by hand.

Formatting never goes through the gate:
a gate check that fails on an unformatted file hands the agent a formatting error and costs it a turn.
lym formats the files itself, with no agent turn, and the gate never sees an unformatted file.
The same holds for lint findings the linter fixes on its own, such as `ruff check --fix`.

## What lym has now

- `langtable.FormatterKind` names one formatter, `go-format`, run in-process by `lym loom fmt <file>` (`internal/loomcli/fmtverb.go`).
  Every other language row names `none`.
- The engines' edit directive tells an agent to fix a Go file's formatting with `lym loom fmt`; it names no other language.
- No language has a lint step of lym's own.
  A hub can only put a check such as `ruff format --check . && ruff check .` into a tier's command,
  which fails the gate on an unformatted file and leaves the fix to the writer or fixer.

## Open design for Discussion

- Per language, the formatter and linter: ruff format and ruff check for Python;
  for TypeScript, prettier or biome, and eslint, chosen from what the repository's `package.json` declares;
  dotnet format for C#; gofmt and go vet for Go.
- Where the tools come from: the worktree's own environment, such as `.venv` through uv or `node_modules`,
  never a tool lym downloads, and what happens when a tool is missing.
- When lym formats with no agent turn: after each edit through the session's edit hook,
  or on the changed files as lym's own step before a gate run or a commit.
- What becomes of a lint finding the linter cannot fix on its own: reported to the agent alongside its edit, or only reported.
- Where the settings live: the language table, the hub's `gate.yaml`, or the repository's own tool config, such as `pyproject.toml`.
- How a hub's language preset turns these on, and how the farm runs them.

## Expected split

One task for the shared mechanism, then one task per language.
