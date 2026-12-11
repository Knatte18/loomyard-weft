# Format every language automatically where a row ends

`language-format-lint` · Task · feature, gate, loom · running · Code-Burler-Review

## What the operator decided (2026-12-11)

lym formats the source files a run changed in every language it supports, with no agent turn, as Go formatting is today.
Only formatters, never linters or lint fixes:
a formatter keeps the code's behaviour, while a lint fix such as import sorting can change it.

- lym formats as its own step where a row ends, before the gate lym runs for that row and before the row's commit.
- An agent's own `lym gate test` calls do not format, so no file changes under an agent mid-work
  and no agent spends a turn or a read on a formatted file.
- The step rewrites only the files the worktree changed.
- Formatting never fails the gate, and the gate never checks formatting.
- A tree that differs from a green tree only by the step's formatting keeps that green result, with no tier run again,
  since a formatter keeps behaviour.

## The formatters

- Python: `ruff format`.
- Go: `gofmt`, as `lym loom fmt` does in-process today; never `goimports`.
- TypeScript: prettier or `biome format`, whichever the repository's `package.json` declares; none when it declares neither.
- C#: `dotnet format whitespace` only, never `style` or `analyzers`.

Each tool comes from the worktree's own environment, such as `.venv` through uv or `node_modules`, never a tool lym downloads.
A missing tool skips that language's formatting and says so in the row's output.
The repository's own tool config, such as `pyproject.toml` or `.prettierrc`, decides the style.

## What lym has now

- `langtable.FormatterKind` names one formatter, `go-format`, run in-process by `lym loom fmt <file>` (`internal/loomcli/fmtverb.go`).
  Every other language row names `none`.
- The engines' edit directive tells an agent to fix a Go file's formatting with `lym loom fmt`.
- The green carry (`.lym/gate/green.json` in a worktree) keys on the tree, so any rewrite after a green gate drops the carry today.

## Left to the run

- Where the step hooks into the rows' gate and commit, and how the carry recognises a formatting-only difference.
- Calls that skip the step, such as a temp checkout, red-first on the base's code and an `-overlay` call.
- Whether the edit directive still names `lym loom fmt` once lym formats on its own.
