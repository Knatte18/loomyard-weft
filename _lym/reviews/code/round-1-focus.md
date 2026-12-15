---
round: 1
focus:
  - "internal/sourceformat/ruff.go and format.go: does ruff resolution use the .venv beside the nearest pyproject.toml above each changed file, falling back to the worktree root's .venv when none is nearer, per the Expected section of the record?"
  - "internal/sourceformat/ruff.go: when a project's .venv is missing, is there a fallback (uv run ruff in that project folder, or ruff on PATH), and does the failure message still say which project was unformatted without posting the old false-alarm line for nested projects?"
  - "internal/sourceformat/format.go and rustfmt.go: the refactor touching shared code paths (grouping files per tool or project) — does it preserve existing behaviour for non-Python languages and the Windows .venv/Scripts/ruff.exe path?"
  - "internal/sourceformat/ruff_test.go and step_integration_test.go: do the tests exercise nested pyproject/.venv resolution, the missing-venv fallback and the root case, and do they still check what their names say?"
  - "docs/languages.md, internal/langtable/langtable.go, internal/sourceformat/doc.go: do the doc and comment changes match the new behaviour and the repository's comment conventions?"
  - "Scope against the answer key: the decision record's Scope, Decisions and Acceptance criteria sections are empty, so judge scope against the Goal and Expected text; is anything in the diff beyond that?"
---

The decision record holds only the imported issue text; the empty sections leave the issue's Expected paragraph as the answer key.
