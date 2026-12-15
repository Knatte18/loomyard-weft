## Goal

````markdown
Imported from [issue #463](https://github.com/Knatte18/loomyard/issues/463).

## What was seen

In a repository whose Python lives in standalone uv projects in subfolders, each with its own `pyproject.toml` and `.venv`, every gate call whose change touches Python posts:

```
Code-Burler-Fix gate: the format step left files unformatted: python: .venv/bin/ruff is absent, so no python file was formatted
```

The repository has no `.venv` at its root by design, so the format step never formats a Python file there.
The line reaches the run's parent orch as mail each time, though the run goes on.

## Cause

`ruffTool` in `internal/sourceformat/format.go` looks for ruff only at `.venv/bin/ruff` under the worktree root (`.venv/Scripts/ruff.exe` on Windows).
No config key names another place; `gate.format` only turns the whole step on or off.

## Workaround

Check the changed files by hand with `uvx ruff format --check <files>` and `uvx ruff check <files>`.

## Expected

For each changed Python file, the format step uses the `.venv` beside the nearest `pyproject.toml` above it, and the worktree root's when there is none nearer.
A project's `.venv` may be missing in a fresh worktree, so a fallback such as `uv run ruff` in that project's folder, or ruff on PATH, would cover it.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - root-venv-without-ruff-blocks-path-fallback (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
