# Format each Python file with the ruff of its own project

The format step looked for ruff only in the `.venv` at the worktree root.
A repository whose Python lives in standalone uv projects in subfolders has no `.venv` there,
so none of its Python files were formatted, and every run posted a note saying so.

The `ruff-format` kind now picks ruff per file, and runs it once per program found:

1. the ruff in the `.venv` beside the nearest `pyproject.toml` above the file that has one;
2. the ruff in the worktree root's `.venv`;
3. the ruff on PATH, for a file in a project with no `.venv` at any of those places, such as one in a fresh worktree.

When only some files of a language are skipped, the note counts them, as in `1 of 2 python files were not formatted`.
When all are skipped, the note keeps its old ending, `no python file was formatted`.

## Design decisions

- **The search goes past a manifest that has no ruff beside it.**
  The members of a uv workspace each have a `pyproject.toml` but share the `.venv` at the workspace root.
- **PATH is used only for a project with no `.venv` at all.**
  A `.venv` without ruff, or a Python file outside any project, is skipped with a note as before:
  nothing there shows that the repository formats with ruff.
- **The ruff on PATH may be another version than the project's lock names**, and can then format differently.
- **`uv run ruff` is not used.**
  It can create an environment and download packages, and the formatters download nothing.
- **A formatter kind now answers its runs and its skips from one function.**
  This replaces the separate program lookup and file split, since the program can now differ between files of one language.
  The `node-package`, `dotnet-whitespace` and `rustfmt` kinds run the same programs with the same arguments as before.

## Merge danger

**Door:** two-way
**Blast radius:** sourceformat
