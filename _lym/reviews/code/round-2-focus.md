---
round: 2
focus:
  - "internal/sourceformat/ruff.go, function ruffOf: settle whether the ruff on PATH is used for a Python file in a nested project when the project's own .venv is missing and the worktree root holds a .venv without ruff but no pyproject.toml, and whether the comment in ruffOf, internal/sourceformat/doc.go and the formatter row of docs/languages.md describe the same condition as the code."
  - "internal/sourceformat/step_integration_test.go: settle whether any subtest this diff adds is generated on an OS it cannot run on and skips inside t.Run, against pattern/PATTERN-test-speed.md, which says a subtest bound to one OS is not generated on another."
  - "internal/sourceformat/format.go, comments of Format and Outcome.Notes: settle whether they match the notes runTool and ruffRuns now post, where one language can have several notes while some of its files are formatted."
---

Focus targets the places the round-1 fixes will touch.
