# Format step finds ruff in each Python file's own project `.venv`

The `ruff-format` formatter looked for ruff only at `.venv/bin/ruff` under the worktree root.
A repository whose Python lives in standalone uv projects in subfolders has no root `.venv`, so no Python file was formatted.
Each format step that touched Python also posted `python: .venv/bin/ruff is absent, so no python file was formatted`.

Now each file takes the ruff in the `.venv` beside the nearest `pyproject.toml` above it that has ruff in it, else the one in the worktree root's `.venv`.
Files that share a ruff are formatted in one `ruff format` run, so a worktree with several projects gets one run per environment.
A `pyproject.toml` with no ruff beside it does not end the search, because a uv workspace's members share their root's `.venv`.

When no `pyproject.toml` above a file has a `.venv` beside it, as in a fresh worktree, the file takes the ruff on PATH.
A `.venv` without ruff beside a project manifest, or a file outside any project, gets no PATH stand-in, since nobody chose ruff for it.
Those files are skipped with a note.

Closes #463

## Design decisions

- `internal/sourceformat` formatter kinds now answer a list of program runs and a list of skips, through `runs` on `formatter`.
  The per-kind `tool` function is gone.
  The other kinds keep their behaviour: `node-package` and `dotnet-whitespace` go through `singleRun`, and `rustfmt` through `rustfmtRuns`.
- A skip note counts its files.
  It reads `python: <path> is absent, so no python file was formatted` when every file is skipped,
  and `python: <path> is absent, so 1 of 2 python files were not formatted` when only some are.
  `<path>` is the ruff the nearest project would have used, such as `a/.venv/bin/ruff`,
  and the note ends `is absent and no ruff program is on PATH` when the PATH stand-in also failed.
  Skips with the same reason share one note.
- Only the PATH stand-in is implemented for a project whose `.venv` is missing.
  The issue also offered `uv run ruff` in the project's folder; it is not implemented.
- The new logic is in `internal/sourceformat/ruff.go`.
  `docs/languages.md`, the `internal/sourceformat/doc.go` package comment and the `FormatterRuffFormat` comment in `internal/langtable/langtable.go` describe the new lookup.
- No config key is added.
  `gate.format` still only turns the step on or off.

## To check by hand

- In `ruffOf`, `internal/sourceformat/ruff.go`, a `.venv` without ruff gets no PATH stand-in,
  so a project whose `.venv` lacks ruff is skipped with a note.
  Check that this fits the repositories the step runs on, and how it behaves when the worktree root has a `.venv` without ruff.
- The tests and the build were not run.
  The new cases are `TestRuffRuns` in `internal/sourceformat/ruff_test.go`
  and the `AProjectInASubfolder_IsFormattedByItsOwnRuff` subtest of `TestStepRun`, which is not generated on Windows.
  The Windows layout (`.venv/Scripts/ruff.exe`) is covered only by the tests' own branching, not by a Windows run.

## Merge danger

**Door:** two-way
**Blast radius:** sourceformat
